# Configuração e Instalação

**[Certo]** Baseado em `.env.example`, `app/core/config.py`, `docker-compose.yml`, `Dockerfile` e `README.md`.

## Variáveis de ambiente

Copie `.env.example` para `.env` e preencha. Definidas em `app/core/config.py` (`pydantic-settings`, lê de `.env`):

| Variável | Default no código | Para quê serve |
|---|---|---|
| `SUPABASE_URL` | `""` | URL do projeto Supabase; usada para Storage e para montar a JWKS URL de validação de token |
| `SUPABASE_SERVICE_ROLE_KEY` | `""` | Usada apenas para Storage (bucket configurável), com credenciais privilegiadas |
| `SUPABASE_JWT_SECRET` | `""` | Declarada na config, mas **não é lida em nenhum ponto do código de validação de JWT** — ver [[Inconsistências Conhecidas|Inconsistencias-Conhecidas]] |
| `SUPABASE_STORAGE_BUCKET` | `"imagens"` | Bucket usado para upload/remoção de imagens |
| `DATABASE_URL` | `postgresql+asyncpg://postgres:postgres@localhost:5432/postgres` | Conexão direta ao Postgres (local ou Supabase) via `asyncpg` |
| `GITHUB_TOKEN` | `""` | Token para autenticar chamadas à API do GitHub (opcional; sem ele, rate limit público do GitHub se aplica) |
| `GITHUB_REPO` | `"cafebugado/agendas_eventos"` | Repo consultado por `/github/*` (frontend) |
| `GITHUB_REPO_BACKEND` | `"cafebugado/backendEventos"` | Repo backend consultado por `/github/*` |
| `SENTRY_DSN` | `""` | Ativa o Sentry se preenchida; vazio = Sentry desligado, sem erro |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | `""` | Ativa OpenTelemetry (traces) se preenchida |
| `OTEL_EXPORTER_OTLP_HEADERS` | `""` | Header de autenticação do endpoint OTLP |
| `SERVICE_NAME` | `"backend-eventos"` | Nome do serviço, aparece em todo log (campo `service`) e no OpenTelemetry |
| `ENVIRONMENT` | `"development"` | `development`, `preview` ou `production`. Na Vercel o valor vem de `VERCEL_ENV` automaticamente; só defina `ENVIRONMENT` para forçar |
| `LOG_LEVEL` | `"INFO"` | `DEBUG`, `INFO`, `WARNING`, `ERROR` ou `CRITICAL` |
| `OAUTH_REDIRECT_URL` | `""` | URL de callback pós-login social (OAuth GitHub/Google via Supabase) |
| `CORS_ORIGINS` | `"http://localhost:5173,http://localhost:4200"` | Lista separada por vírgula das origens permitidas |

**[Palpite]** O `.env.example` do repositório traz um `CORS_ORIGINS` de exemplo diferente do default do código (inclui `https://agendas-eventos.vercel.app`), o que é normal — é só um exemplo mais próximo de produção, não uma inconsistência.

## Obtendo o `.env` de desenvolvimento (time)

As credenciais reais ficam centralizadas no repositório privado `cafebugado/backendeventos-env` (só arquivos `.env`, sem código).

Pré-requisitos: acesso de leitura a esse repositório + login no GitHub CLI (`gh auth login`).

```bash
./scripts/fetch-env.ps1   # Windows
./scripts/fetch-env.sh    # Linux/Mac
```

O script clona/atualiza o repo de env, copia `dev.env` para `.env` na raiz (perguntando antes de sobrescrever um `.env` local diferente). Use `-Up` (PowerShell) ou `--up` (Bash) para subir `docker compose up --build` em seguida.

> Nota de segurança presente no `README.md`: versionar segredos em texto puro, mesmo em repositório privado, não é ideal a longo prazo — mantenha acesso restrito e rotacione `SUPABASE_SERVICE_ROLE_KEY`, `SUPABASE_JWT_SECRET` e `GITHUB_TOKEN` quando alguém sair do time.

## Rodando localmente

### Com Docker

```bash
docker compose up --build
```

Sobe a API em `http://localhost:8000` (Swagger em `/docs`) e um Postgres local em `localhost:5432` para desenvolvimento. `docker-compose.yml` monta `./app` como volume (hot reload) e faz o serviço `api` esperar o `db` ficar saudável (`pg_isready`).

Em produção, `DATABASE_URL` aponta para o Postgres do Supabase — o Postgres do `docker-compose.yml` é só para desenvolvimento local.

### Sem Docker

```bash
python -m venv .venv
.venv/Scripts/activate  # ou: source .venv/bin/activate (Linux/Mac)
pip install -e ".[dev]"
cp .env.example .env    # preencha as variáveis
uvicorn app.main:app --reload
```

## Testes e qualidade

Os mesmos comandos que o CI roda:

```bash
ruff check app tests
ruff format --check app tests   # para corrigir: ruff format app tests
mypy app
pytest --cov=app --cov-report=term-missing
```

A versão do `ruff` é fixa (`ruff==0.17.6` no `pyproject.toml`, mesma `rev` no `.pre-commit-config.yaml`) para o pre-commit e o CI formatarem igual. Depois de atualizar a `develop`, rode `pip install -e ".[dev]"` de novo.

**[Certo]** Confirmado em `tests/conftest.py`: os testes de integração usam SQLite em memória via `aiosqlite` (não dependem de um Postgres real) e mockam o cliente JWKS para gerar tokens válidos com uma chave EC gerada na hora — não usam `SUPABASE_JWT_SECRET`.

Cobertura mínima exigida no CI: **55%** (`fail_under` em `pyproject.toml`).
