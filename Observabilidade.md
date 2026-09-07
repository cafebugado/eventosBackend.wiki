# Observabilidade

**[Certo]** Esta página resume `docs/OBSERVABILIDADE.md` (já presente e bem escrito no repositório) e adiciona o cruzamento com o código. Para o passo a passo completo de configuração de cada ferramenta, o arquivo original continua sendo a referência: `docs/OBSERVABILIDADE.md`.

O backend roda como **função serverless na Vercel** — não há processo de longa duração para ser "raspado" (scrape) por uma ferramenta como Prometheus tradicional. Por isso as 3 ferramentas abaixo foram escolhidas por funcionarem em modo **push**.

## As 3 ferramentas (todas opcionais, ativadas só se a env var correspondente estiver preenchida)

| Ferramenta | Resolve | Env var que ativa | Código |
|---|---|---|---|
| **Sentry** | Erros não tratados, stack trace, contexto da requisição, agrupamento de issues | `SENTRY_DSN` | `app/core/logging.py` (`setup_logging()`), chamado em `app/main.py` |
| **structlog** | Logs estruturados em JSON | sempre ativo (não depende de env var) | `app/core/logging.py` |
| **OpenTelemetry → Grafana Cloud** | Tracing distribuído, latência por endpoint | `OTEL_EXPORTER_OTLP_ENDPOINT` + `OTEL_EXPORTER_OTLP_HEADERS` | `app/core/telemetry.py` (`setup_telemetry(app)`), instrumenta automaticamente todas as rotas via `FastAPIInstrumentor` |

Se a variável relevante está vazia, a ferramenta correspondente simplesmente não inicializa — sem erro, sem overhead.

Taxa de amostragem do Sentry: `traces_sample_rate=0.1` (10% das requisições geram dados de performance; erros são sempre 100% capturados).

## Health check

`GET /health` (`app/routers/meta.py`) executa `SELECT 1` no banco antes de responder:
- `200 {"status": "ok", "database": "ok"}`
- `503 {"status": "error", "database": "unreachable"}`

Use em qualquer serviço de uptime monitoring — o comentário no próprio código observa que a versão antiga desse endpoint sempre retornava `200`, mesmo com o banco fora do ar.

## Como adicionar um log estruturado em qualquer parte do código

```python
import structlog

logger = structlog.get_logger(__name__)
logger.info("evento_criado", evento_id=evento.id, usuario_id=user_id)
```

Os pares chave-valor entram automaticamente como campos JSON — sem formatação manual de string.

## Onde ver cada coisa

- **Logs**: local, direto no terminal do `uvicorn`; em produção, `vercel logs <projeto>` ou aba "Logs" no dashboard da Vercel.
- **Erros (Sentry)**: painel do Sentry → projeto do backend → "Issues".
- **Traces (Grafana)**: Grafana Cloud → "Explore" → datasource de traces (Tempo) → filtrar por `Service Name = backend-eventos`.

## Ponto de atenção

`docs/OBSERVABILIDADE.md` referencia um arquivo `vercel.json` na raiz do projeto como parte da explicação de por que o modelo push foi escolhido. Esse arquivo não existe no repositório neste momento — ver [[Inconsistências Conhecidas|Inconsistencias-Conhecidas]].
