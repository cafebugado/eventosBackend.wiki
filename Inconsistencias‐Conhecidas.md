# Inconsistências Conhecidas (documentação vs. código)

**[Certo]** Esta página existe porque, ao gerar a wiki lendo o código-fonte diretamente, encontrei divergências reais entre o que o `README.md`/`docs/OBSERVABILIDADE.md` afirmam e o que o código de fato faz. Nenhuma delas é grave, mas todas podem custar tempo de debugging a quem confiar só na documentação escrita. Recomendo corrigir o texto ou o código (conforme o caso) para os dois pararem de se contradizer.

## 1. Algoritmo de validação de JWT

- **O que o `README.md` diz** (linha 78): o backend valida o `access_token` com **HS256** e `SUPABASE_JWT_SECRET`.
- **O que o código faz** (`app/core/security.py`): busca a chave pública via **JWKS** do Supabase (`GET {SUPABASE_URL}/auth/v1/.well-known/jwks.json`) e valida com **ES256** (assinatura assimétrica). `SUPABASE_JWT_SECRET` é declarada em `app/core/config.py` mas não é lida em nenhum outro arquivo do código de produção.
- **Confirmação adicional**: `tests/conftest.py` mocka o `PyJWKClient` e gera tokens de teste com uma chave EC (`ec.generate_private_key(ec.SECP256R1())`) — coerente com ES256, incoerente com HS256/segredo compartilhado.
- **Por que importa**: se alguém tentar configurar validação HS256 manualmente achando que é isso que o backend faz, ou tentar debugar um erro de token achando que `SUPABASE_JWT_SECRET` está envolvido, vai perder tempo num caminho que não existe no código atual.
- **Ação sugerida**: atualizar o `README.md` para descrever o fluxo JWKS/ES256 real, e decidir se `SUPABASE_JWT_SECRET` deve ser removida da config (morta) ou se havia um plano de usá-la que não foi concluído.

## 2. Papel default de um usuário

- **O que o `README.md` diz** (linha 80): "Papéis (`super_admin` > `admin` > `moderador`, default `moderador`)".
- **O que o código faz**: `DEFAULT_ROLE = Role.PARTICIPANTE` em `app/rbac/roles.py`, usado como fallback quando não existe linha em `user_roles`. Além disso, `AuthService.register` e `AuthService.oauth_callback` **gravam explicitamente** `Role.PARTICIPANTE` para todo usuário novo. O único lugar onde `moderador` aparece como default é a coluna do banco (`UserRole.role`, `default=Role.MODERADOR`) — que só se manifesta se uma linha for inserida em `user_roles` sem especificar o papel, fora do fluxo normal da aplicação.
- **Por que importa**: é uma diferença de privilégio real. Um usuário novo recebe `participante` (o papel mais baixo da hierarquia, sem `canDeleteEvents`, `canManageTags` etc.), não `moderador` como o README sugere. Do ponto de vista de segurança isso é o comportamento mais seguro — mas alguém lendo só o README pode assumir erroneamente que todo cadastro já nasce com poderes de moderação.
- **Ação sugerida**: corrigir a frase no `README.md` para "default `participante` no cadastro; a coluna do banco tem `moderador` como default técnico, mas não é o caminho usado pela aplicação".

## 3. `docs/OBSERVABILIDADE.md` referencia um `vercel.json` que não existe no repositório

- O documento diz, ao justificar a escolha de ferramentas de observabilidade em modo push: "o backend roda como função serverless na Vercel (`vercel.json`)", com link `../vercel.json`.
- Não encontrei esse arquivo na raiz do repositório clonado nesta análise (`git clone` raso do branch padrão). `.vercel/` está no `.gitignore` (config local da Vercel CLI), mas isso não explica a ausência de um `vercel.json` versionado.
- **[Palpite]** Três explicações possíveis, que só alguém do time pode confirmar: (a) o projeto usa configuração "zero-config" da Vercel para Python e nunca teve `vercel.json`, e o link no doc está simplesmente errado; (b) o arquivo existia e foi removido num commit posterior à escrita do doc; (c) ele existe em outro branch não coberto por este clone raso.
- **Ação sugerida**: verificar se o arquivo existe em algum branch/estado do repositório; se não existir, corrigir o link em `docs/OBSERVABILIDADE.md` ou explicar a configuração real de deploy na Vercel.

## 4. Nome da permissão `canUploadImages` não é usado por upload de imagem nenhum além de eventos

- A permissão `canUploadImages` (que inclui `participante`) só é usada nas rotas `POST/DELETE /events/{id}/image`.
- Todas as rotas de `app/routers/gallery.py` — inclusive `POST /gallery/albums/{id}/photos`, que também é literalmente um upload de imagem — usam `canManageGaleria` (que **não** inclui `participante`).
- **Por que importa**: é só um detalhe de nomenclatura, não um bug funcional, mas pode confundir quem for adicionar uma nova rota de upload e assumir, pelo nome, que `canUploadImages` é a permissão "certa" para qualquer upload de imagem no sistema.

---

Nenhum desses pontos impede o funcionamento do sistema — são divergências entre a intenção documentada e o comportamento real. Tratei como prioridade alta só o item 1 e o item 2, porque envolvem segurança/autenticação e são o tipo de coisa que gera confusão séria em debugging de produção.
