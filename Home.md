# Radar Semanal

Boletim quantitativo de ações e FIIs brasileiros. O projeto usa dados públicos,
score multifatorial, histórico, backtest e modelos de Machine Learning em modo
sombra para apoiar análise — não constitui recomendação de investimento.

## Visão geral

- **FIIs:** Fundsexplorer, coletado via Selenium.
- **Ações:** tabela pública do Fundamentus, sem conta ou token.
- **Ranking:** Top 20 de FIIs e Top 20 de ações após filtros fixos e quartis.
- **Dashboard:** rankings, recorrência, indicadores, benchmarks, backtests e ML.
- **Dados:** snapshots incrementais, Parquet, Excel e JSON leve para o site.

## Execução e resultado

O workflow **Weekly FII Screener** roda toda segunda-feira às 08h BRT
(`0 11 * * 1`) e também pode ser iniciado em **Actions → Weekly FII Screener →
Run workflow**.

Os resultados ficam no [dashboard](https://italostatonato.github.io/stock-screener-automation/),
nos artefatos da execução e, quando rodado localmente com
`SCREENER_EXCEL_OUTPUT_DIR`, em uma pasta sincronizada escolhida pelo usuário.

## Páginas

- [[Como Funciona]]
- [[Dashboard]]
- [[Metodologia de Filtros]]
- [[Modelos ML]]
- [[Configuração (config.yaml)]]
- [[Fontes de Dados]]
- [[Como Rodar Localmente]]
- [[Troubleshooting]]
