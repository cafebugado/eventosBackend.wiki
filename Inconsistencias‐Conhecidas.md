# Inconsistências Conhecidas (documentação vs. código)

**[Certo]** Divergências e pontos de atenção entre o que a documentação diz e o que o código faz. Revisado contra a `develop` em 2026-12-09.

## Abertos

### 1. `GET /health` responde `500`, e não `503`, quando o banco está fora do ar

- **O que o código promete** (`app/routers/meta.py`): roda `SELECT 1` dentro de um `try` e, se falhar, responde `503 {"status": "error", "database": "unreachable"}`.
- **O que acontece**: o endpoint recebe a sessão via `Depends(get_db)`, e o `get_db` (`app/db/session.py`, linha 35) já executa `SELECT set_config('app.current_user_id', ...)` ao abrir a sessão, antes de o endpoint rodar. Com o banco fora do ar, a exceção (`ConnectionRefusedError`, do asyncpg) estoura ali, fora do `try`, e cai no handler genérico: `500 {"detail": "Erro interno do servidor. Tente novamente."}`.
- **Como reproduzir**: subir a API com `DATABASE_URL` apontando para um Postgres que não está rodando e chamar `GET /health`.
- **Por que importa**: monitores de uptime (inclusive o `discord-health.yml`) ainda percebem a queda, mas não conseguem diferenciar "banco fora" de um erro qualquer da aplicação, e o contrato documentado (`503`) não é cumprido. Surgiu em 2026-07-23, quando o `get_db` passou a gravar o usuário para os triggers de auditoria.

### 2. `SUPABASE_JWT_SECRET` é configuração morta

- A validação de JWT usa a chave pública do **JWKS** do Supabase com **ES256** (`app/core/security.py`). `SUPABASE_JWT_SECRET` é declarada em `app/core/config.py` e aparece no `.env.example`, mas não é lida por nenhum outro arquivo.
- **Ação sugerida**: remover da config e do `.env.example`, ou registrar para que ela foi mantida.

### 3. Default da coluna `user_roles.role` é `moderador`, mas a aplicação usa `participante`

- `UserRole.role` tem `default=Role.MODERADOR` a nível de coluna. Já a aplicação usa `DEFAULT_ROLE = Role.PARTICIPANTE` como fallback, e `AuthService.register`/`AuthService.oauth_callback` gravam `participante` explicitamente.
- O default da coluna só se manifesta se alguém inserir uma linha em `user_roles` sem informar o papel (fora do fluxo da aplicação), e nesse caso a pessoa ganharia mais privilégio do que deveria.
- **Ação sugerida**: alinhar o default da coluna para `participante` (exige revisão Alembic).

### 4. `docs/OBSERVABILIDADE.md` tem link para um `vercel.json` que não existe

- O documento diz que o backend roda como função serverless na Vercel e linka `../vercel.json`. O projeto usa a detecção automática (zero-config) da Vercel para Python, a partir de `api/index.py`, e nunca teve esse arquivo versionado.
- **Ação sugerida**: trocar o link por uma explicação da configuração real (zero-config, entrypoint `api/index.py`).

### 5. O nome `canUploadImages` sugere mais do que ela cobre

- A permissão `canUploadImages` (que inclui `participante`) só é usada em `POST/DELETE /events/{id}/image`.
- As rotas de `app/routers/gallery.py`, inclusive `POST /gallery/albums/{id}/photos`, que também é upload de imagem, usam `canManageGaleria` (que **não** inclui `participante`).
- Não é bug funcional, mas pode confundir quem adicionar uma nova rota de upload e assumir pelo nome que `canUploadImages` é a permissão certa.

## Resolvidos

- **README descrevia validação de JWT com HS256 e `SUPABASE_JWT_SECRET`** — corrigido: o `README.md` agora descreve o fluxo JWKS/ES256 real.
- **README dizia que o papel default era `moderador`** — corrigido: o `README.md` agora diz que todo usuário novo recebe `participante`.
