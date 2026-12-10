# Backend Eventos — Wiki

API REST em Python (FastAPI) que concentra a lógica de negócio da agenda de eventos do Café Bugado. Usa o Supabase apenas como Postgres (conexão direta via `asyncpg`), Auth (JWT) e Storage — não como camada de regras de negócio.

> Esta wiki foi gerada a partir da leitura direta do código-fonte do repositório (`cafebugado/eventosBackend`, branch padrão) em 2026-09-07 e revisada contra a `develop` em 2026-12-09. Trechos marcados **[Certo]** vêm de leitura direta de arquivo; **[Provável]** são inferências razoáveis a partir do código; **[Palpite]** são suposições que precisam de confirmação de alguém do time.

## Visão geral rápida

| Item | Valor |
|---|---|
| Framework | FastAPI + Pydantic v2 |
| ORM | SQLAlchemy 2.0 (async) + asyncpg |
| Migrations | Alembic |
| Banco | Postgres (hospedado no Supabase) |
| Auth | Supabase Auth (JWT), validado localmente via JWKS |
| Storage de imagens | Supabase Storage (bucket `imagens`) |
| Deploy | Vercel (função serverless, entrypoint `api/index.py`) — ver [[Inconsistências Conhecidas|Inconsistencias-Conhecidas]] |
| Testes | Pytest + pytest-asyncio + SQLite em memória |
| CI | GitHub Actions (lint, type-check, testes, build Docker, commitlint) |

## Páginas desta wiki

- [[Arquitetura]] — camadas (Router → Service → Repository → Model), estrutura de pastas, decisões de design registradas no repositório.
- [[Configuração e Instalação|Configuracao-e-Instalacao]] — variáveis de ambiente, como rodar local com/sem Docker, como obter o `.env` do time.
- [[Autenticação e RBAC|Autenticacao-e-RBAC]] — fluxo de login/registro/OAuth, papéis, matriz de permissões.
- [[Modelo de Dados|Modelo-de-Dados]] — as 10 tabelas mapeadas em `app/models`, campos, relacionamentos, constraints.
- [[Referência da API|Referencia-da-API]] — todos os endpoints, agrupados por domínio, com método, permissão exigida e resposta.
- [[Fluxo de Eventos|Fluxo-de-Eventos]] — máquina de estados do campo `status` do evento (rascunho → em análise → publicado/recusado → arquivado).
- [[Observabilidade]] — Sentry, structlog, OpenTelemetry/Grafana Cloud, `/health`.
- [[Contribuindo e CI|Contribuindo-e-CI]] — fluxo de branches, Conventional Commits, checklist de PR, pipeline de CI.
- [[Inconsistências Conhecidas|Inconsistencias-Conhecidas]] — divergências e pontos de atenção entre documentação e código que ainda estão abertos.

## Domínios do sistema

- **Auth** (`/auth`) — login por senha, cadastro, OAuth (GitHub/Google), troca e reset de senha, via Supabase Auth.
- **Eventos** (`/events`) — CRUD, publicação/aprovação/reprovação, estatísticas, recomendação de eventos relacionados, upload de imagem.
- **Tags** (`/tags`, `/events/{id}/tags`) — categorização de eventos.
- **Usuários e papéis** (`/users`) — perfil próprio, atribuição de papéis (RBAC).
- **Comunidades** (`/communities`).
- **Galeria** (`/gallery`) — álbuns e fotos, ligados a eventos ou comunidades.
- **Contribuidores** (`/contributors`) — perfis de contribuidores do projeto, com dados vindos da API do GitHub.
- **Auditoria** (`/audit-logs`) — leitura de um log de auditoria populado por triggers SQL no Postgres (o backend não escreve nele).
- **GitHub** (`/github/*`) — estatísticas do repositório (stars, commits, PRs, contribuidores), com cache em memória de 5 min.
- **Dashboard** (`/dashboard/summary`) — resumo do painel admin; o conteúdo varia conforme o papel de quem consulta.
- **Meta** (`/health`, `/og`, `/sitemap.xml`).
