# Server Monitoring & Time-Series Forecasting
**Objetivo:** construir um laboratório local de monitoramento de CPU e memória RAM de um servidor Linux, com previsão de utilização para as próximas quatro horas. Não há necessidade de cloud ou API paga. Este guia é uma implementação própria inspirada no repositório [Time-Series-Forecasting](https://github.com/akashdv25/Time-Series-Forecasting), não uma cópia dele. Você será responsável por escrever, executar, testar e explicar os componentes. O roteiro não foi executado integralmente no seu computador; os checkpoints são critérios de aceitação, não resultados já obtidos.

**Resultado Esperado:**Um servidor Linux monitorado por duas rotas: Node Exporter → Prometheus → Grafana (visualização de métricas em tempo real), e Telegraf → InfluxDB → Python/SARIMA → Streamlit (previsão). O MLflow armazena os experimentos e modelos. Todos os componentes são locais e gratuitos para este laboratório. O escopo não inclui classificação de eventos, segurança de redes, métricas de disco ou aplicação à construção civil.

| Serviço | Endereço local | Função |
|---|---|---|
| Node Exporter | http://localhost:9100/metrics | Expor métricas do servidor |
| Prometheus | http://localhost:9090 | Coletar métricas a cada 15s |
| Grafana | http://localhost:3000 | Dashboard operacional |
| InfluxDB | http://localhost:8086 | Armazenar séries temporais |
| Telegraf | Sem interface web | Coletar CPU e memória |
| MLflow | http://localhost:5000 | Registrar experimentos e modelos |
| Streamlit | http://localhost:8501 | Exibir histórico e previsão de quatro horas |

## Arquitetura e escopo
```mermaid
flowchart LR
    H[Linux host] --> N[Node Exporter]
    N --> P[Prometheus]
    P --> G[Grafana]
    H --> T[Telegraf]
    T --> I[InfluxDB 2.x]
    I --> E[Python ingestion]
    E --> C[Preprocessing]
    C --> M[SARIMA training]
    M --> F[Model inference]
    M --> L[MLflow]
    F --> S[Streamlit]

Prometheus e InfluxDB recebem métricas por caminhos independentes, não em série. Grafana apresenta observabilidade operacional; Streamlit mostra análises e previsões. Os sete serviços do projeto de referência ficarão no Docker Compose. O pipeline Python roda no host em ambiente virtual, como no repositório original. A estrutura será construída progressivamente para facilitar a depuração. A avaliação temporal e o baseline são apenas controles de qualidade das previsões, não uma funcionalidade adicional.