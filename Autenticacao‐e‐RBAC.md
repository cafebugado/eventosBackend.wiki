# Autenticação e RBAC

**[Certo]** Baseado em `app/core/security.py`, `app/services/auth_service.py`, `app/rbac/roles.py`, `app/rbac/permissions.py`, `app/routers/auth.py`, `app/routers/users.py`, `app/models/user_role.py`.

## Como a autenticação funciona

1. Login/cadastro continuam acontecendo no **Supabase Auth**. O backend nunca recebe senha diretamente para validar sessão — ele recebe um `access_token` (JWT) no header `Authorization: Bearer <token>`.
2. `app/core/security.py` valida esse token assim:
   - Busca a chave de assinatura pública via **JWKS** do próprio Supabase (`GET {SUPABASE_URL}/auth/v1/.well-known/jwks.json`), usando `jwt.PyJWKClient` com cache (`lru_cache`).
   - Decodifica o token com **algoritmo `ES256`** (assinatura assimétrica de curva elíptica) e `audience="authenticated"`.
   - Extrai `sub` (id do usuário) e `email` do payload.
3. A variável `SUPABASE_JWT_SECRET` **não é usada em nenhum lugar do fluxo de validação** — só existe na configuração. Os testes mockam o `PyJWKClient` e assinam tokens com uma chave EC gerada na hora. Ver [[Inconsistências Conhecidas|Inconsistencias-Conhecidas]].
4. `get_optional_user` é a mesma validação, mas retorna `None` em vez de lançar `401` — usada em endpoints públicos que mudam de comportamento se o usuário estiver logado (ex.: `GET /events/slug/{slug}`).

## Papéis (roles)

Definidos em `app/rbac/roles.py`, tabela `user_roles` (1 papel por usuário, `UNIQUE(user_id)`):

| Papel | Hierarquia | Observação |
|---|---|---|
| `super_admin` | 3 (mais alto) | Gerencia qualquer papel |
| `admin` | 2 | Só pode atribuir/remover o papel `moderador`; não pode alterar papéis de `admin`/`super_admin` (regra aplicada em `RoleService`, não mostrada aqui em detalhe) |
| `moderador` | 1 | Default a nível de **coluna do banco** (`UserRole.role` tem `default=Role.MODERADOR`) |
| `participante` | 0 (mais baixo) | Default **em runtime**, quando não existe linha em `user_roles` para o usuário (`DEFAULT_ROLE = Role.PARTICIPANTE`), e é o papel atribuído explicitamente em `register()` e no primeiro login OAuth |

**[Certo]** O default de coluna (`moderador`) e o default da aplicação (`participante`) são diferentes. Na prática, todo fluxo de cadastro (`AuthService.register`, `AuthService.oauth_callback`) grava explicitamente `Role.PARTICIPANTE` para o novo usuário, e o fallback em memória quando não há registro também é `PARTICIPANTE`. Ou seja, um usuário novo real nunca vira `moderador` "por default" — ele vira `participante`. O default de coluna só se manifestaria se alguém inserisse uma linha em `user_roles` sem especificar `role` manualmente (fora do fluxo normal da aplicação). Isso é bom do ponto de vista de segurança (privilégio mínimo). O `README.md` já descreve o comportamento real; o default da coluna continua listado em [[Inconsistências Conhecidas|Inconsistencias-Conhecidas]].

## Matriz de permissões (`app/rbac/permissions.py`)

Espelha (segundo comentário no código) `src/hooks/useUserRole.js` do frontend:

| Permissão | Papéis autorizados |
|---|---|
| `canCreateEvents` | super_admin, admin, moderador, participante |
| `canEditEvents` | super_admin, admin, moderador, participante |
| `canDeleteEvents` | super_admin, admin, moderador |
| `canPublishEvents` | super_admin, admin, moderador |
| `canManageTags` | super_admin, admin, moderador |
| `canDeleteTags` | super_admin, admin, moderador |
| `canManageContributors` | super_admin, admin |
| `canManageUsers` | super_admin, admin |
| `canUploadImages` | super_admin, admin, moderador, participante |
| `canSaveSettings` | super_admin, admin, moderador |
| `canManageComunidades` | super_admin, admin, moderador |
| `canManageGaleria` | super_admin, admin, moderador |

Duas dependencies FastAPI usam essa matriz: `require_role(*roles)` (papel precisa estar exatamente na lista) e `require_permission(nome)` (resolve a lista de papéis a partir da tabela acima). Ambas retornam `403` com a mesma mensagem genérica ("Permissão insuficiente para esta ação") quando o papel não está autorizado.

**Importante**: como o backend conecta ao Postgres com credenciais privilegiadas (bypass de Row Level Security), **toda** a autorização de fato acontece nesse código Python — não há uma segunda camada de proteção no banco.

## Fluxo de registro (`POST /auth/register`)

1. Cria o usuário no Supabase Auth (`client.auth.sign_up`), com `nome`/`sobrenome` nos metadados.
2. Se o e-mail já existir, retorna `409` (erro tratado explicitamente).
3. Faz upsert do perfil (`user_profiles`) e do papel (`user_roles`, sempre `PARTICIPANTE`) no Postgres via SQLAlchemy.
4. Tenta login imediato — só funciona se a confirmação de e-mail estiver desabilitada no projeto Supabase; caso contrário, retorna `confirmacao_pendente: true` sem token.

## Fluxo OAuth (GitHub/Google)

- `GET /auth/oauth/{provider}` — só aceita `github` ou `google`; inicia o fluxo via `supabase-py` e retorna a URL de redirecionamento (usa `OAUTH_REDIRECT_URL` se configurada).
- `POST /auth/oauth/callback` — troca o código por sessão. Se for o primeiro login desse usuário (`user_roles` ainda não tem linha), cria papel `PARTICIPANTE` e tenta popular `nome`/`sobrenome`/`avatar_url` a partir dos metadados vindos do provider social.

## Rate limit nas rotas de auth

`slowapi`, por IP: `POST /auth/login` 10/min, `POST /auth/register` 5/min, `POST /auth/reset-password` 5/min. Acima disso a API responde `429`.

## Troca de senha e reset

- `POST /auth/update-password` — reautentica com a senha atual antes de trocar (evita que um token roubado sozinho baste para trocar a senha).
- `POST /auth/reset-password` — dispara e-mail de reset via Supabase; **[Certo]** o código captura erro do Supabase e não revela ao cliente se o e-mail existe ou não, para evitar enumeração de contas — mas devolve `204` de qualquer forma independente do resultado interno.
