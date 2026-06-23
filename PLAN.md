# QualDate — Plano do Projeto

> App para descobrir lugares para dates/encontros, com categorias, avaliações e
> listas curadas pelos usuários (no estilo "playlist" de um streaming de música).
> Documento vivo: serve de contexto para desenvolvimento (inclusive via Claude Code).

---

## 1. Visão geral

QualDate, tecnicamente, junta três domínios:

- **Geolocalização** — buscar lugares por proximidade ("perto de mim", dentro de um raio).
- **Conteúdo gerado por usuário** — avaliações (nota + comentário).
- **Curadoria social** — listas ordenadas de lugares, públicas ou privadas, compartilháveis.

---

## 2. Decisões travadas

| Tema | Decisão |
|------|---------|
| Frontend | **Next.js** (web primeiro; mobile/Expo numa fase futura) |
| Backend | **Python + FastAPI** (API REST própria) |
| Banco | **PostgreSQL self-hosted via Docker** (imagem PostGIS) — sem Supabase |
| Auth | **Própria** (JWT, hash de senha, refresh tokens) |
| Fonte dos lugares | **Híbrida**: Google Places API + cadastro manual |
| Nível | Intermediário (familiaridade com React/web) |

### Stack detalhada

**Backend (FastAPI)**
- FastAPI + Pydantic v2 (validação e schemas)
- SQLAlchemy 2.0 (ORM, estilo `Mapped`/`mapped_column`)
- Alembic (migrations)
- GeoAlchemy2 (tipos PostGIS dentro do SQLAlchemy)
- PyJWT (tokens) + passlib[bcrypt] **ou** argon2 (hash de senha)
- Gerenciador de deps: `uv` (recomendado) ou Poetry
- Uvicorn (servidor ASGI)

**Banco**
- PostgreSQL **com PostGIS** — imagem Docker `postgis/postgis` (NÃO a `postgres` pura)
- Volume nomeado para persistência

**Frontend (Next.js)**
- Next.js 15 (App Router) + TypeScript
- Tailwind CSS + shadcn/ui
- TanStack Query (cache/data fetching contra a API)
- React Hook Form + Zod

**Mapas e lugares**
- Mapbox GL (ou Google Maps JS) para o mapa
- Google Places API (Autocomplete + Place Details) para importar lugares reais

**Infra / dev**
- Docker Compose (sobe banco + api num comando)
- Pgadmin opcional para inspecionar o banco

---

## 3. Arquitetura

Dois serviços independentes; o FastAPI é o backend único e compartilhável
(web hoje, mobile amanhã).

```
┌─────────────────┐        ┌─────────────────┐
│  Next.js (web)  │        │  Expo (futuro)  │
│  UI + TanStack  │        │  UI             │
└────────┬────────┘        └────────┬────────┘
         │   REST (JSON) + cookie httpOnly
         └────────────┬──────────────┘
                      ▼
        ┌───────────────────────────┐
        │       FastAPI (API)       │
        │  Routers · Auth · Pydantic│
        │  SQLAlchemy + GeoAlchemy2 │
        └────────────┬──────────────┘
                     ▼
        ┌───────────────────────────┐
        │  PostgreSQL + PostGIS      │  ← Docker (imagem postgis/postgis)
        └───────────────────────────┘
                     ▲
                     │ (importação sob demanda)
             ┌───────────────┐
             │ Google Places │
             └───────────────┘
```

### Estrutura de pastas sugerida

```
qualdate/
├── docker-compose.yml
├── backend/
│   ├── Dockerfile
│   ├── pyproject.toml          # uv/Poetry
│   ├── alembic/                # migrations
│   └── app/
│       ├── main.py
│       ├── core/               # config (settings), security (jwt/hash)
│       ├── db/                 # engine, session, Base
│       ├── models/             # SQLAlchemy: user, place, review, list...
│       ├── schemas/            # Pydantic
│       ├── api/                # routers: auth, places, reviews, lists
│       └── services/           # regra de negócio, integração Google Places
└── frontend/                   # Next.js
```

---

## 4. Modelo de dados

> Auth própria ⇒ existe uma tabela `users` nossa (FKs apontam para ela, não mais para `auth.users`).

### Tabelas

```sql
users (
  id          uuid pk default gen_random_uuid(),
  email       text unique not null,
  senha_hash  text not null,
  nome        text,
  avatar      text,
  criado_em   timestamptz default now()
)

refresh_tokens (              -- permite revogar/logout de verdade
  id          uuid pk default gen_random_uuid(),
  user_id     uuid references users(id) on delete cascade,
  token_hash  text not null,  -- guardar o hash, nunca o token cru
  expira_em   timestamptz not null,
  revogado    boolean default false,
  criado_em   timestamptz default now()
)

categories (
  id    uuid pk default gen_random_uuid(),
  nome  text not null,
  slug  text unique not null,
  icone text
)

places (
  id              uuid pk default gen_random_uuid(),
  nome            text not null,
  descricao       text,
  categoria_id    uuid references categories(id),
  location        geography(point, 4326) not null,   -- PostGIS
  endereco        text,
  cidade          text,
  fotos           text[],
  source          text not null check (source in ('google','user')),
  google_place_id text unique,                        -- só quando source='google'
  created_by      uuid references users(id),
  criado_em       timestamptz default now()
)
-- create index places_location_gist on places using gist (location);

reviews (
  id         uuid pk default gen_random_uuid(),
  user_id    uuid references users(id) not null,
  place_id   uuid references places(id) not null,
  nota       int not null check (nota between 1 and 5),
  comentario text,
  criado_em  timestamptz default now(),
  unique (user_id, place_id)
)

lists (
  id        uuid pk default gen_random_uuid(),
  user_id   uuid references users(id) not null,
  titulo    text not null,
  descricao text,
  capa      text,
  publica   boolean default false,
  criado_em timestamptz default now()
)

list_places (                  -- as "faixas" da playlist; 'posicao' = ordem
  list_id       uuid references lists(id) on delete cascade,
  place_id      uuid references places(id) on delete cascade,
  posicao       int not null,
  adicionado_em timestamptz default now(),
  primary key (list_id, place_id)
)
```

### Exemplo de model SQLAlchemy 2.0 (places)

```python
from geoalchemy2 import Geography
from sqlalchemy.orm import Mapped, mapped_column

class Place(Base):
    __tablename__ = "places"
    id: Mapped[uuid.UUID] = mapped_column(primary_key=True, default=uuid.uuid4)
    nome: Mapped[str]
    location: Mapped[str] = mapped_column(Geography("POINT", srid=4326))
    source: Mapped[str]                       # 'google' | 'user'
    google_place_id: Mapped[str | None] = mapped_column(unique=True)
    # ...
```

> **Atenção Alembic + GeoAlchemy2:** habilitar a extensão PostGIS na primeira migration
> (`CREATE EXTENSION IF NOT EXISTS postgis;`) e revisar os índices espaciais que o
> GeoAlchemy2 gera automaticamente — costuma exigir ajuste manual no arquivo de migration.

---

## 5. Autenticação (própria)

- **Hash de senha:** bcrypt (passlib) ou argon2id. Nunca armazenar senha em texto.
- **Tokens (PyJWT):**
  - *access token* curto (~15 min) — enviado nas requisições protegidas.
  - *refresh token* longo — usado para obter novos access tokens.
  - Guardar o **hash** dos refresh tokens em `refresh_tokens` para poder revogar (logout real, "sair de todos os dispositivos").
  - Rotacionar o refresh token a cada uso (rotation) — mais seguro.
- **FastAPI:** `OAuth2PasswordBearer` + uma dependency `get_current_user` que valida o JWT
  e injeta o usuário nas rotas protegidas.
- **Onde o frontend guarda o token (decisão):**
  - **Recomendado:** cookie **httpOnly + Secure + SameSite** setado pela API (imune a roubo via XSS).
  - Alternativa mais simples e menos segura: `localStorage` + header `Authorization: Bearer`.
  - Com cookie httpOnly: configurar **CORS com `allow_credentials=True`** e origem explícita
    (não pode usar `*`), e o front faz `fetch(..., { credentials: "include" })`.

### Endpoints de auth (mínimos)
- `POST /auth/register`
- `POST /auth/login` → seta cookies / devolve tokens
- `POST /auth/refresh`
- `POST /auth/logout` → revoga refresh token
- `GET  /auth/me`

---

## 6. Docker

`docker-compose.yml` (esqueleto):

```yaml
services:
  db:
    image: postgis/postgis:16-3.4      # PostGIS já incluso
    environment:
      POSTGRES_USER: qualdate
      POSTGRES_PASSWORD: dev
      POSTGRES_DB: qualdate
    ports: ["5432:5432"]
    volumes: ["pgdata:/var/lib/postgresql/data"]

  api:
    build: ./backend
    env_file: ./backend/.env
    depends_on: [db]
    ports: ["8000:8000"]
    # command: uvicorn app.main:app --host 0.0.0.0 --reload

volumes:
  pgdata:
```

> Padrão de dev comum: rodar **só o `db` no Docker** e a API local (com reload rápido),
> ou subir os dois. O frontend Next.js normalmente roda fora do compose (`npm run dev`).

---

## 7. Fluxos-chave

### 7.1 Importar lugar do Google
1. Front: Google Places **Autocomplete**.
2. Ao selecionar, o backend busca **Place Details**.
3. `upsert` em `places` usando `google_place_id` como chave de conflito (não duplica).
4. `source = 'google'`.

### 7.2 Cadastro manual
- `source = 'user'`, `created_by = usuário atual`, `google_place_id = null`.
- Upload de foto: salvar em storage (disco/volume ou um S3/MinIO) e guardar a URL.

### 7.3 Busca por proximidade (PostGIS)
```sql
select p.*,
       ST_Distance(p.location, ST_MakePoint(:lng, :lat)::geography) as distancia
from places p
where ST_DWithin(p.location, ST_MakePoint(:lng, :lat)::geography, :raio)
  and (:categoria_id is null or p.categoria_id = :categoria_id)
order by distancia;
```
Expor como endpoint `GET /places/nearby?lat=&lng=&raio=&categoria=`.

### 7.4 Listas (playlists)
- Adicionar lugar → insere em `list_places` com a próxima `posicao`.
- Reordenar → atualiza `posicao`. Pública → compartilhar por link.

---

## 8. Segurança / autorização

Sem RLS do Supabase, a autorização é **na aplicação** (FastAPI):
- `places`/`categories`: leitura pública; criar exige login; editar/apagar lugar
  `source='user'` só pelo `created_by`.
- `reviews`: cada um só mexe nas próprias; uma por usuário por lugar.
- `lists`: leitura pública só se `publica = true`; dono edita as suas.
- Centralizar checagens em dependencies/serviços reutilizáveis.

---

## 9. Roadmap por fases

> Regra: só avança quando a fase anterior está **no ar e funcionando ponta a ponta**.

### Fase 0 — Setup
- [ ] Estrutura `backend/` (FastAPI + uv) e `frontend/` (Next.js)
- [ ] `docker-compose.yml` com `db` (postgis/postgis) subindo
- [ ] Conexão SQLAlchemy + Alembic; migration inicial com `CREATE EXTENSION postgis`
- [ ] **Auth completa**: register/login/refresh/logout/me + hash + JWT + cookies httpOnly
- [ ] Front consumindo a API com login funcionando

### Fase 1 — MVP de lugares
- [ ] Models/migrations `categories` + `places`
- [ ] CRUD de lugar (cadastro manual + upload de foto)
- [ ] Importação via Google Places (autocomplete + details + upsert)
- [ ] `GET /places/nearby` (PostGIS) + filtro por categoria
- [ ] Mapa com marcadores no front

### Fase 2 — Avaliações
- [ ] Model/migration `reviews`
- [ ] Dar nota + comentar (impedir duplicada); média por lugar

### Fase 3 — Listas (playlists)
- [ ] Models `lists` + `list_places`
- [ ] Criar/editar lista, adicionar/remover/reordenar, pública vs privada, link

### Fase 4 — Social / descoberta
- [ ] Seguir listas, feed/descoberta por proximidade + nota, perfil público

### Futuro
- "Modo casal" (lista compartilhada), histórico de dates, recomendações, app Expo sobre a mesma API.

---

## 10. Armadilhas conhecidas (instruções p/ Claude Code)

Pontos onde a geração de código costuma errar neste stack. **Dar instrução explícita
sobre cada um quando for implementar a parte correspondente.**

### 10.1 Primeira migration do Alembic com PostGIS
Sintoma: o `alembic upgrade` quebra porque a extensão não existe ou porque há índices
espaciais duplicados (o GeoAlchemy2 cria o índice automaticamente e o autogenerate
também emite um `CREATE INDEX`, gerando conflito).

Instruções:
- Na **primeira** migration, antes de qualquer tabela:
  `op.execute("CREATE EXTENSION IF NOT EXISTS postgis")` (e o `DROP EXTENSION` no `downgrade`).
- Revisar o arquivo gerado pelo autogenerate e **remover o `CREATE INDEX` espacial duplicado**
  (deixar apenas um índice GIST em `location`).
- Conferir que os `import` do GeoAlchemy2 entraram no topo da migration (o autogenerate às vezes esquece).

### 10.2 Cookie httpOnly + CORS
Sintoma: o cookie de auth não é enviado/recebido entre o front (Next.js) e a API (FastAPI),
ou o navegador bloqueia por CORS.

Instruções:
- No FastAPI, `CORSMiddleware` com **`allow_credentials=True`** e **origens explícitas**
  (lista de URLs do front) — **nunca** `allow_origins=["*"]` junto com credentials.
- No front, toda chamada autenticada usa **`credentials: "include"`** (fetch) ou o equivalente no cliente HTTP.
- Cookie setado com `httponly=True`, `secure=True` (em prod) e `samesite` adequado
  (`lax` em geral; `none` + `secure` se front e API ficarem em domínios diferentes).
- Em dev, alinhar as portas/origens (ex.: `localhost:3000` ↔ `localhost:8000`) na lista de CORS.

---

## 11. Considerações importantes

- **PostGIS:** usar a imagem `postgis/postgis`; criar índice GIST em `location`;
  usar `geography` (metros), não `geometry` (graus).
- **Google Places — Termos e custo:** pode-se guardar o `place_id` permanentemente,
  mas há restrição de cache dos demais campos. Tem cota grátis mas exige billing ativo;
  conferir os preços atuais antes de escalar.
- **CORS:** com cookies httpOnly, `allow_credentials=True` + origem explícita; nada de `*`.
- **Segredos:** `.env` para chaves (Google, JWT secret, credenciais do banco); nunca commitar.

---

## 12. Próximos passos

1. Rodar o setup da Fase 0 (estrutura + docker + auth).
2. Primeira migration com PostGIS.
3. Modelar `places`/`categories` e o endpoint de busca por proximidade.

Quando quiser, peço pra detalhar qualquer fase em tarefas prontas para o Claude Code executar
(incluindo o código inicial de auth e as migrations).