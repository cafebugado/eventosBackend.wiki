# Referência da API

**[Certo]** Lista completa extraída via leitura de todos os arquivos em `app/routers/`. Para o schema interativo (Swagger), suba a API e acesse `/docs`.

Legenda de permissão: **público** = sem autenticação; **autenticado** = qualquer usuário logado (qualquer papel, inclusive `participante`); demais nomes referem-se à matriz de [[Autenticação e RBAC|Autenticacao-e-RBAC]].

## Eventos — prefixo `/events`

| Método | Rota | Permissão | Descrição |
|---|---|---|---|
| GET | `/events` | `canCreateEvents` (na prática, qualquer papel autenticado) | Lista paginada/filtrada; parâmetros `page`, `page_size`, `status`, `date_filter`, `date_from`, `date_to`, `search`, `mine`. Sem parâmetros de filtro, cai numa listagem simples (`limit`/`offset`) em vez de paginada |
| GET | `/events/published` | público | Eventos com `status = 'publicado'` |
| GET | `/events/upcoming` | público | Próximos eventos publicados, ordenados por data/horário |
| GET | `/events/stats` | `canCreateEvents` | Totais gerais (total, publicados, rascunhos, por período) |
| GET | `/events/stats/public` | público | Estatísticas agregadas só de eventos publicados |
| GET | `/events/metrics` | `canCreateEvents` | Métricas detalhadas: por dia da semana, período, modalidade, cidade, status, evolução mensal, top tags |
| GET | `/events/by-period/{periodo}` | público | Eventos publicados filtrados por período (`Matinal`/`Diurno`/`Vespertino`/`Noturno`) |
| GET | `/events/slug/{slug_or_id}` | público (com regras extras se logado) | Busca por slug, com fallback para UUID. Eventos não publicados só aparecem para o dono ou para `admin`/`super_admin` — senão retorna `404` (não `403`, para não revelar existência) |
| GET | `/events/{event_id}` | `canCreateEvents` | Igual à de cima, mas por UUID e exigindo papel mínimo |
| GET | `/events/{event_id}/recommended` | público | Até `limit` eventos futuros publicados, priorizando tags em comum e mesma semana ISO |
| POST | `/events` | `canCreateEvents` | Cria evento. Se quem cria é `participante`, o evento nasce com `status = 'em_analise'` (força revisão) |
| PUT | `/events/{event_id}` | `canEditEvents` | Atualiza. `moderador`/`participante` só podem editar eventos que criaram. Se um `participante` edita um evento `publicado` ou `recusado`, o status volta para `em_analise` automaticamente |
| DELETE | `/events/{event_id}` | `canDeleteEvents` | — |
| POST | `/events/{event_id}/publish` | `canPublishEvents` | Publica direto — bloqueado se o evento estiver `em_analise` (nesse caso precisa passar por `/approve`) |
| POST | `/events/{event_id}/approve` | `admin`/`super_admin` | Aprova evento em revisão → `publicado`, limpa `motivo_recusa` |
| POST | `/events/{event_id}/reject` | `admin`/`super_admin` | Rejeita → `recusado`, exige `motivo` (10–500 caracteres) no corpo |
| POST | `/events/{event_id}/image` | `canUploadImages` | Upload de imagem (multipart); `participante` só no próprio evento |
| DELETE | `/events/{event_id}/image` | `canUploadImages` | Remove a imagem do Storage e do evento |

Ver [[Fluxo de Eventos|Fluxo-de-Eventos]] para a máquina de estados completa do campo `status`.

## Tags — sem prefixo próprio (rotas espalhadas entre `/tags` e `/events/...`)

| Método | Rota | Permissão | Descrição |
|---|---|---|---|
| GET | `/tags` | público | Lista todas as tags |
| POST | `/tags` | `canManageTags` | Cria tag |
| PUT | `/tags/{tag_id}` | `canManageTags` | Atualiza |
| DELETE | `/tags/{tag_id}` | `canDeleteTags` | Remove |
| GET | `/events/tags-map` | público | Mapa evento→tags em lote (evita N+1 no frontend) |
| GET | `/events/{event_id}/tags` | público | Tags de um evento específico |
| PUT | `/events/{event_id}/tags` | `canCreateEvents` | Substitui o conjunto de tags do evento. `participante` só pode alterar tags de eventos que criou (senão `403`) |

## Usuários e papéis — prefixo `/users`

| Método | Rota | Permissão | Descrição |
|---|---|---|---|
| GET | `/users/me/role` | autenticado | Papel do usuário logado |
| GET | `/users` | `super_admin` | Lista todos os usuários com papel |
| GET | `/users/moderators` | `admin`/`super_admin` | Lista moderadores (visão restrita para admin) |
| PUT | `/users/{user_id}/role` | `admin`/`super_admin` | Atribui papel — regra de quem pode atribuir o quê fica em `RoleService`, não no router |
| DELETE | `/users/{user_id}/role` | `admin`/`super_admin` | Remove papel (volta ao default) |
| GET | `/users/me/profile` | autenticado | Perfil do próprio usuário (`user_profiles`) |
| PUT | `/users/me/profile` | autenticado | Upsert do próprio perfil |

## Auth — prefixo `/auth`

| Método | Rota | Permissão | Descrição |
|---|---|---|---|
| POST | `/auth/login` | público (10/min por IP) | E-mail + senha via Supabase Auth |
| POST | `/auth/register` | público (5/min por IP) | Cadastro; cria perfil e papel `participante` |
| GET | `/auth/oauth/{provider}` | público | Inicia OAuth (`github` ou `google`) |
| POST | `/auth/oauth/callback` | público | Troca código por sessão |
| GET | `/auth/me` | autenticado | Dados do usuário logado (papel + perfil) |
| POST | `/auth/update-password` | autenticado | Exige a senha atual |
| POST | `/auth/reset-password` | público (5/min por IP) | Dispara e-mail de reset; sempre `204` |

## Comunidades — prefixo `/communities`

| Método | Rota | Permissão | Descrição |
|---|---|---|---|
| GET | `/communities` | público | — |
| POST | `/communities` | `canManageComunidades` | — |
| PUT | `/communities/{community_id}` | `canManageComunidades` | — |
| DELETE | `/communities/{community_id}` | `canManageComunidades` | — |

## Galeria — prefixo `/gallery`

| Método | Rota | Permissão | Descrição |
|---|---|---|---|
| GET | `/gallery/albums` | público | — |
| GET | `/gallery/albums/public` | público | Variante com nome do evento/comunidade/autor já resolvidos, para o frontend público |
| POST | `/gallery/albums` | `canManageGaleria` | Cria álbum |
| PUT | `/gallery/albums/{album_id}` | `canManageGaleria` | — |
| DELETE | `/gallery/albums/{album_id}` | `canManageGaleria` | — |
| POST | `/gallery/albums/{album_id}/photos` | `canManageGaleria` | Upload de foto (multipart) — **não** usa `canUploadImages` como o nome da permissão sugeriria |
| POST | `/gallery/albums/{album_id}/photos/url` | `canManageGaleria` | Adiciona foto por URL (sem upload) |
| PUT | `/gallery/photos/{photo_id}` | `canManageGaleria` | Atualiza legenda/ordem |
| DELETE | `/gallery/photos/{photo_id}` | `canManageGaleria` | — |

## Contribuidores — prefixo `/contributors`

| Método | Rota | Permissão | Descrição |
|---|---|---|---|
| GET | `/contributors` | público | — |
| GET | `/contributors/github/{username}` | público (30/min por IP) | Busca dados de um usuário direto na API do GitHub |
| GET | `/contributors/{contributor_id}` | público | — |
| POST | `/contributors` | `canManageContributors` | — |
| PUT | `/contributors/{contributor_id}` | `canManageContributors` | — |
| DELETE | `/contributors/{contributor_id}` | `canManageContributors` | — |

## Auditoria — prefixo `/audit-logs`

| Método | Rota | Permissão | Descrição |
|---|---|---|---|
| GET | `/audit-logs` | `admin`/`super_admin` | Paginado, filtros por `user_id`, `action`, `entity`, intervalo de datas |
| GET | `/audit-logs/users` | `admin`/`super_admin` | Lista de usuários presentes no log |

## Dashboard — prefixo `/dashboard`

| Método | Rota | Permissão | Descrição |
|---|---|---|---|
| GET | `/dashboard/summary` | autenticado | Resumo do painel: contagem de eventos (total, hoje, semana, mês, ano, diurno, noturno, meus eventos), próximos 5 eventos. Por papel: pendentes de revisão só para `admin`/`super_admin`; contagens de comunidades, contribuidores, fotos e usuários só vêm preenchidas (senão `null`) se o papel tiver a permissão correspondente (`canManageComunidades`, `canManageContributors`, `canManageGaleria`, `canManageUsers`); atividade recente só com `canManageUsers` |

## GitHub — prefixo `/github`

Todas públicas, cada uma limitada a **30 requisições/minuto por IP** (`slowapi`) e com cache em memória de **5 minutos** (não distribuído — se a API rodar em múltiplas instâncias/lambdas, cada uma tem seu próprio cache):

| Método | Rota | Descrição |
|---|---|---|
| GET | `/github/repo-stats` | Stars, forks, issues abertas, watchers |
| GET | `/github/commits` | Últimos N commits (default 5) |
| GET | `/github/prs` | Últimos N pull requests |
| GET | `/github/contributors` | Top N contribuidores |

Todas aceitam `?repo=` opcional para sobrescrever o repositório default (`GITHUB_REPO`/`GITHUB_REPO_BACKEND` conforme o contexto).

## Meta — sem prefixo

| Método | Rota | Permissão | Descrição |
|---|---|---|---|
| GET | `/health` | público | Roda `SELECT 1` no banco antes de responder; `200` se ok. Deveria responder `503` com o banco inacessível, mas hoje responde `500` (ver [[Inconsistências Conhecidas|Inconsistencias-Conhecidas]]) |
| GET | `/og` | público | Metadados Open Graph para `/eventos/{slug}` do frontend; tem fallback para valores default se o slug não existir |
| GET | `/sitemap.xml` | público | Sitemap XML com URLs estáticas + uma entrada por evento publicado |

**[Certo]** `/og` e `/sitemap.xml` usam uma constante `_BASE_URL = "https://agendas-eventos.vercel.app"` fixa no código (`app/routers/meta.py`), não uma variável de ambiente — se o domínio de produção mudar, é preciso editar e reimplantar o código, não só uma env var.
