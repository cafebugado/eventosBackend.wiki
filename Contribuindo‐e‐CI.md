# Contribuindo e CI

**[Certo]** Resumo de `CONTRIBUTING.md` e `.github/workflows/ci.yml`. Para o passo a passo completo (inclusive o comando de branch protection via `gh api`), o `CONTRIBUTING.md` na raiz do repositório é a fonte primária — esta página é um resumo para quem só quer o essencial sem sair da wiki.

## Fluxo de branches

| Branch | Papel |
|---|---|
| `main` | Produção. Só recebe merge de `develop` ou de `hotfix/*`. Protegida: exige PR + CI verde, sem push direto |
| `develop` | Integração. Base para novas features/correções. Também protegida |
| `feat/<nome>` | Nova funcionalidade, a partir de `develop` |
| `fix/<nome>` | Correção de bug, a partir de `develop` |
| `refactor/`, `perf/`, `test/`, `ci/`, `docs/`, `chore/` | Demais tipos, alinhados ao Conventional Commits, a partir de `develop` |
| `hotfix/<nome>` | Correção urgente, a partir de `main`, mergeada de volta em `main` **e** `develop` |

O prefixo oficial para funcionalidades é `feat/`. Branches antigas com `feature/` continuam válidas, mas branches novas usam `feat/`.

**PRs de fork não são aceitas.** Só membros do time contribuem, com branch no próprio `cafebugado/eventosBackend` (a Vercel não gera preview de PR de fork sem autorização manual).

```bash
git checkout develop
git pull origin develop
git checkout -b feat/nome-da-feature
# commits...
git push -u origin feat/nome-da-feature
# abrir PR para develop
```

Deploy é automático via Vercel (conectada ao GitHub) — push em `main` = produção, PRs e outras branches = preview deployments. O GitHub Actions cuida só do quality gate.

## Padrão de commits (Conventional Commits)

```
tipo(escopo opcional): descrição curta no imperativo
```

Tipos aceitos: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`, `ci`, `build`.

Validado automaticamente no CI (job `commitlint`, via Commitizen) em todo Pull Request.

Setup local recomendado:

```bash
pip install -e ".[dev]"
pre-commit install --hook-type commit-msg --hook-type pre-commit
```

Isso ativa: validação da mensagem de commit antes de aceitar, e `ruff --fix` + `ruff format` automáticos nos arquivos alterados (se algum arquivo for reformatado, o commit para: revise, `git add` de novo e commite). Para escrever a mensagem de forma guiada, `cz commit` no lugar de `git commit`.

## Checklist antes de abrir um Pull Request

- `ruff check app tests` sem erros.
- `ruff format --check app tests` sem erros.
- `mypy app` sem erros.
- `pytest --cov=app --cov-report=term-missing` passando (cobertura mínima: **55%**).
- Se houve mudança de schema, incluir a revisão Alembic correspondente.
- Commits seguem Conventional Commits.
- PR aponta para `develop` (ou `main`, só em `hotfix/*`).
- Descrição do PR explica o que mudou e por quê.

## Pipeline de CI (`.github/workflows/ci.yml`)

Dispara em push/PR para `main` e `develop`. Três jobs independentes:

1. **`test`** — Python 3.12, `pip install -e ".[dev]"`, depois `ruff check app tests`, `ruff format --check app tests`, `mypy app`, `pytest --cov=app --cov-report=term-missing`.
2. **`docker-build`** — `docker build -t backend-eventos:ci .` (garante que a imagem builda, não faz push/deploy).
3. **`commitlint`** — só em PRs; roda `cz check --rev-range origin/<base>..HEAD` para validar todos os commits do PR.

Além do CI, há dois workflows de Discord que só observam eventos e nunca bloqueiam merge: `discord-notify.yml` (issues, PRs, reviews, CI, deploys e commits nos canais do time) e `discord-health.yml` (verifica o `/health` de produção a cada 5 min e avisa só quando o estado muda).

## Branch protection (referência)

Aplicado via GitHub em `main` e `develop`: exige PR com no mínimo 1 aprovação, exige os checks `test`, `docker-build` e `commitlint` verdes, bloqueia push direto e force-push/delete de branch, vale também para admins.

Diferença entre as duas: a `develop` exige branch atualizada com a base antes do merge (`strict`); a `main` **não** exige. Cada release `develop` → `main` cria na `main` um commit de merge que não existe na `develop`, e com `strict` ligado o release seguinte travaria em "out-of-date". Por isso todo hotfix precisa ser levado também para a `develop`.

Comando de referência (requer admin no repositório) documentado no `CONTRIBUTING.md`, usando `gh api repos/cafebugado/eventosBackend/branches/<branch>/protection`.
