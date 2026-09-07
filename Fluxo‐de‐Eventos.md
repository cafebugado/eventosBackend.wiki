# Fluxo de Eventos (máquina de estados de `status`)

**[Certo]** Reconstruído a partir de `app/services/evento_service.py` e `app/schemas/evento.py`. Este fluxo não está documentado em nenhum lugar do repositório além do código — é o ponto mais importante para quem for mexer em `EventoService` sem quebrar uma regra de negócio.

## Estados possíveis (`CheckConstraint` no banco)

`rascunho`, `publicado`, `arquivado`, `em_analise`, `recusado`

Default do schema Pydantic e da coluna: `publicado`.

## Como um evento muda de estado

```
                     cria (participante)
                            │
                            ▼
                      em_analise ───reject(admin/super_admin, motivo)───► recusado
                            │                                                 │
                     approve(admin/super_admin)                    edita (participante) [1]
                            │                                                 │
                            ▼                                                 │
                       publicado ◄─────────────────────────────────────────┘
                            │
                  edita (participante) [1]
                            │
                            ▼
                      em_analise  (volta ao topo)

  cria (moderador/admin/super_admin) ──► entra com o status que o payload pedir (default: publicado)
  publish(canPublishEvents)           ──► força publicado, mas é bloqueado se o evento estiver em_analise
```

[1] Regra em `EventoService.update_event`: se quem edita é `participante` **e** o evento estava `publicado` ou `recusado`, o `status` é forçado para `em_analise` e `motivo_recusa` é limpo — mesmo que o payload da requisição não mencione `status`. Ou seja, um participante não consegue editar um evento já aprovado sem reenviá-lo para revisão.

## Quem pode fazer o quê (resumo)

| Ação | Quem pode | Efeito |
|---|---|---|
| Criar evento | qualquer papel autenticado (`canCreateEvents`) | Se o criador é `participante`, o evento nasce `em_analise` independentemente do que foi enviado no payload |
| Editar evento | dono do evento (se `moderador`/`participante`) ou qualquer `admin`/`super_admin` (`canEditEvents`) | `moderador`/`participante` só editam o que criaram; editar um evento `em_analise` como não-revisor é bloqueado (`ForbiddenError`) |
| Publicar (`/publish`) | `canPublishEvents` (`moderador`+) | Bloqueado se o evento estiver `em_analise` — nesse caso é preciso `/approve` |
| Aprovar (`/approve`) | `admin`/`super_admin` | Só sentido para eventos `em_analise`; limpa `motivo_recusa` |
| Rejeitar (`/reject`) | `admin`/`super_admin` | Exige `motivo` com 10–500 caracteres; evento vai para `recusado` |
| Deletar | `canDeleteEvents` (`moderador`+) | Sem soft delete — é `DELETE` de fato, com cascade em `evento_tags` |

## Visibilidade por status

`app/routers/events.py`, função `_can_view_event`:
- `publicado` → visível para todo mundo (inclusive anônimo).
- Qualquer outro status → visível só para quem tem papel `admin`/`super_admin`, ou para o próprio criador do evento.
- Quando a visibilidade é negada, a API responde `404` (não `403`) — decisão deliberada para não revelar a um usuário não autorizado que um evento com aquele slug/id existe.

## Ordenação especial para revisores

Em `GET /events`, quando quem consulta é `admin`/`super_admin` e nenhum filtro de `status` foi passado, a listagem usa `pending_first=True` — eventos `em_analise` aparecem primeiro na lista, funcionando como uma fila de moderação implícita.
