# Arquitetura

**[Certo]** Estrutura confirmada por leitura direta de `app/` e do `README.md` do repositório.

## Camadas

```
Router (FastAPI) -> Service (regra de negócio) -> Repository (queries) -> Model (SQLAlchemy)
                              |
                          Schema (Pydantic)
```

- `app/routers/*.py` — endpoints HTTP. Cada router declara suas próprias dependências de autenticação/RBAC (`require_role`, `require_permission`, `get_optional_user`) endpoint a endpoint — não há um middleware global de autorização.
- `app/api/deps.py` — providers de services para injeção via `Depends` (`get_tag_service`, `get_evento_service`). Hoje só as rotas de tags usam; os outros routers ainda instanciam o service dentro do endpoint (`Service(db)`). Nos testes, dá para trocar o service com `app.dependency_overrides`.
- `app/services/*.py` — regras de negócio: geração de slug, cálculo de recomendações, transições de status de evento, RBAC de papéis, integração com Storage/GitHub.
- `app/repositories/*.py` — acesso a dados via SQLAlchemy, sem regra de negócio.
- `app/models/*.py` — 10 entidades SQLAlchemy: `Evento`, `EventoTag`, `Tag`, `Comunidade`, `Contribuinte`, `GaleriaAlbum`, `GaleriaFoto`, `UserProfile`, `UserRole` e `AuditLog`.
- `app/schemas/*.py` — DTOs Pydantic de entrada/saída (validação, formato de resposta).
- `app/rbac/` — enum de papéis (`roles.py`) e matriz de permissões + dependencies (`permissions.py`).
- `app/integrations/` — `supabase_client.py` (cliente Supabase compartilhado, `get_supabase_client`), `supabase_storage.py` (upload/remoção de imagens no bucket `imagens`; imagens são convertidas para WebP e enviadas com cache de 1 ano), `supabase_auth_client.py` (login por senha), `github.py` (API pública do GitHub, cache em memória de 5 min, TTL fixo).
- `app/utils/` — `image.py` (redimensiona para no máximo 1600 px e converte para WebP qualidade 80), `slug.py` (geração de slug determinística) e `event_date.py` (parsing de `data_evento` no formato `DD/MM/YYYY`) — **[Certo]** o código comenta explicitamente que são compatíveis com `src/utils/slug.js` e `src/utils/eventDate.js` do frontend, ou seja, a lógica foi propositalmente duplicada em duas linguagens para manter paridade de comportamento.

## Estrutura de pastas (raiz do repo)

```
api/index.py          # entrypoint da função serverless na Vercel: importa app.main:app
app/
  api/                 # providers de dependência (deps.py)
  core/                # config, exceptions, logging, telemetry, security, middleware (request id), rate limiter
  db/                  # Base declarativa e sessão async
  integrations/        # GitHub, Supabase Storage, Supabase Auth
  models/              # entidades SQLAlchemy
  rbac/                # papéis e permissões
  repositories/        # acesso a dados
  routers/              # endpoints
  schemas/             # DTOs Pydantic
  services/            # regras de negócio
  utils/               # slug, datas, imagem, validadores, redes sociais
  main.py              # cria o FastAPI app, registra middlewares e routers
alembic/               # migrations
docs/OBSERVABILIDADE.md
scripts/               # fetch-env (.env do time) e otimização das imagens já existentes
tests/
Dockerfile, docker-compose.yml
CONTRIBUTING.md
```

## Decisões de design registradas (extraídas do `README.md`, conferidas no código)

- **`data_evento` permanece `TEXT`** no formato `DD/MM/YYYY` (não é `DATE` nativo do Postgres), por compatibilidade com dados já existentes. **[Certo]** confirmado em `app/models/evento.py` (coluna `Text`) e validado via regex em `app/schemas/evento.py` (`_DATA_EVENTO_RE = r"^\d{2}/\d{2}/\d{4}$"`).
- **Auditoria via triggers SQL existentes**: a tabela `audit_log` é populada por triggers do Postgres definidos fora deste repositório (migrations SQL 001–018 do Supabase, não as migrations Alembic locais). O backend só expõe leitura em `GET /audit-logs` e `GET /audit-logs/users`. Para o trigger saber quem fez a mudança, `get_db` (`app/db/session.py`) grava o usuário autenticado em `app.current_user_id` no início de cada sessão.
- **Schema do banco já existe no Supabase.** A revisão Alembic `0001_baseline` não executa DDL — é preciso rodar `alembic stamp 0001` após configurar `DATABASE_URL`, sem recriar tabelas. Novas mudanças de schema devem partir dessa baseline.
- **Autorização é feita inteiramente em Python**, não via Row Level Security do Postgres — porque o backend se conecta ao banco com credenciais privilegiadas que fazem bypass de RLS. Toda a matriz de permissões vive em `app/rbac/permissions.py`.
- **Migração incremental do frontend**: a intenção documentada é o frontend passar a consumir esta API no lugar de `@supabase/supabase-js` para operações de negócio, mantendo o Supabase só para login/sessão, com uma feature flag (`VITE_USE_PYTHON_BACKEND`) para migrar domínio por domínio. **[Palpite]** não há como confirmar, só pelo código deste repositório, se essa migração já está em andamento ou apenas planejada — isso depende do estado do repositório do frontend.

## Deploy

**[Certo]** `api/index.py` apenas importa `app` de `app.main` — é o padrão de entrypoint que a Vercel espera para funções Python serverless. `CONTRIBUTING.md` confirma: "a Vercel está conectada diretamente ao repositório GitHub [...] Não há step de deploy no GitHub Actions — o CI cuida apenas do quality gate". Push em `main` gera deploy de produção; PRs geram preview deployments.

O projeto usa a detecção automática (zero-config) da Vercel para Python: **não existe `vercel.json`** no repositório. O `docs/OBSERVABILIDADE.md` ainda tem um link para esse arquivo — ver [[Inconsistências Conhecidas|Inconsistencias-Conhecidas]].
