# Modelo de Dados

**[Certo]** Extraído diretamente de `app/models/*.py` (10 tabelas). Todas as tabelas já existem no Supabase (criadas por migrations SQL fora deste repositório, 001–018); as migrations Alembic locais (`alembic/versions`) tratam apenas de evoluções incrementais a partir da baseline.

Revisões Alembic atuais: `0001` baseline (sem DDL), `0002` LinkedIn e data de nascimento no perfil, `0003` expansão do perfil, `0004` índice em `eventos(status, data_evento)`, `0005` `eventos.created_by`, `0006` status de revisão (`em_analise`, `recusado`), `0007` `eventos.motivo_recusa`.

## `eventos` (model `Evento`)

| Coluna | Tipo | Constraints |
|---|---|---|
| `id` | UUID | PK |
| `nome` | text | not null |
| `slug` | text | not null, **unique**, indexado |
| `descricao` | text | opcional |
| `data_evento` | text | not null, formato `DD/MM/YYYY` (não é `DATE`), indexado |
| `horario` | text | not null |
| `dia_semana` | text | not null |
| `periodo` | text | `CHECK IN ('Matinal','Diurno','Vespertino','Noturno')` |
| `link` | text | not null |
| `imagem` | text | opcional (URL pública no Storage) |
| `modalidade` | text | opcional |
| `endereco`, `cidade`, `estado` | text | opcionais |
| `status` | text | not null, default `'publicado'`, `CHECK IN ('rascunho','publicado','arquivado','em_analise','recusado')`, indexado |
| `motivo_recusa` | text | opcional, preenchido quando `status = 'recusado'` |
| `created_by` | UUID | FK lógica para `auth.users(id)` — **sem constraint de FK real**, pois essa tabela é gerenciada pelo Supabase Auth fora deste schema |
| `created_at`, `updated_at` | timestamptz | `server_default=now()`, `updated_at` também `onupdate=now()` |

Relacionamento: `Evento.evento_tags` (1:N com `EventoTag`, `cascade="all, delete-orphan"`).

## `evento_tags` (tabela associativa, model `EventoTag`)

| Coluna | Tipo | Constraints |
|---|---|---|
| `id` | UUID | PK |
| `evento_id` | UUID | FK → `eventos.id`, `ON DELETE CASCADE` |
| `tag_id` | UUID | FK → `tags.id`, `ON DELETE CASCADE` |
| `created_at` | timestamptz | default now |

`UNIQUE(evento_id, tag_id)` — um evento não pode ter a mesma tag duas vezes.

## `tags` (model `Tag`)

| Coluna | Tipo | Constraints |
|---|---|---|
| `id` | UUID | PK |
| `nome` | text | not null, **unique** |
| `cor` | text | not null, default `#2563eb` |
| `created_at`, `updated_at` | timestamptz | default now / onupdate |

## `comunidades` (model `Comunidade`)

| Coluna | Tipo | Constraints |
|---|---|---|
| `id` | UUID | PK |
| `nome` | text | not null, **unique** |
| `created_by` | UUID | FK lógica (auth.users), sem constraint |
| `created_at`, `updated_at` | timestamptz | |

## `contribuintes` (model `Contribuinte`)

Perfis de contribuidores do projeto, exibidos publicamente.

| Coluna | Tipo | Constraints |
|---|---|---|
| `id` | UUID | PK |
| `github_username` | text | not null, **unique** |
| `nome` | text | not null, indexado |
| `avatar_url`, `github_url` | text | not null |
| `linkedin_url`, `portfolio_url` | text | opcionais |
| `created_at`, `updated_at` | timestamptz | |

## `galeria_albuns` / `galeria_fotos` (models `GaleriaAlbum`, `GaleriaFoto`)

`GaleriaAlbum`:
- `evento_id` — FK opcional → `eventos.id`, `ON DELETE SET NULL`, **unique** (um álbum por evento no máximo).
- `comunidade_id` — FK opcional → `comunidades.id`, `ON DELETE SET NULL`.
- `created_by`, `created_at`, `updated_at`.
- Relação `fotos` (1:N, cascade delete-orphan).

`GaleriaFoto`:
- `album_id` — FK → `galeria_albuns.id`, `ON DELETE CASCADE`.
- `url` (not null), `storage_path` (opcional), `legenda` (opcional), `ordem` (int, default 0), `uploaded_by`, `created_at`.

## `user_profiles` (model `UserProfile`)

PK é o próprio `user_id` (UUID), sem coluna `id` separada — 1:1 com o usuário do Supabase Auth.

Campos: `nome`, `sobrenome`, `github_username`, `linkedin_url`, `avatar_url`, `data_nascimento` (date), `genero`, `whatsapp`, `provider` (ex.: `"email"`, `"github"`, `"google"`), `cargo_atual`, `empresa`, `area_atuacao`, `nivel_experiencia`, `portfolio_url`, `bio` — todos opcionais exceto o `user_id`. Só tem `updated_at` (não tem `created_at`).

## `user_roles` (model `UserRole`)

| Coluna | Tipo | Constraints |
|---|---|---|
| `id` | UUID | PK |
| `user_id` | UUID | not null, **unique** (1 papel por usuário) |
| `role` | enum Postgres `app_role` | not null, default `'moderador'` **a nível de coluna** — ver [[Autenticação e RBAC|Autenticacao-e-RBAC]] e [[Inconsistências Conhecidas|Inconsistencias-Conhecidas]] para o porquê isso não reflete o comportamento real da aplicação |
| `created_at`, `updated_at` | timestamptz | |

## `audit_log` (model `AuditLog`)

Só leitura pelo backend — é populada por **triggers SQL** definidos fora deste repositório.

| Coluna | Tipo | Constraints |
|---|---|---|
| `id` | UUID | PK |
| `user_id` | UUID | opcional, indexado |
| `action` | text | `CHECK IN ('INSERT','UPDATE','DELETE')`, indexado |
| `entity` | text | not null, indexado (nome da tabela afetada) |
| `entity_id` | text | opcional |
| `changes` | JSON/JSONB | opcional (diff da mudança) |
| `created_at` | timestamptz | indexado |

## Diagrama de relacionamentos (simplificado)

```
eventos ──< evento_tags >── tags
   │
   └──< galeria_albuns >── galeria_fotos
                │
          comunidades ──< galeria_albuns

auth.users (Supabase, fora deste schema)
   ├── user_profiles (1:1, PK = user_id)
   ├── user_roles (1:1, UNIQUE user_id)
   └── created_by em: eventos, comunidades, galeria_albuns, galeria_fotos (FK lógica, sem constraint)
```
