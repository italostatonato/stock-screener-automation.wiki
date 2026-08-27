# Como Funciona

## Pipeline

1. **Coleta** — Selenium acessa o Fundsexplorer para FIIs; uma requisição HTTP
   consulta a tabela pública do Fundamentus para ações
2. **Limpeza** — normaliza valores monetários, percentuais e inteiros (formato BR → numérico)
3. **Filtro em duas camadas**:
   - Filtros fixos eliminam ativos com dados ausentes ou fora de qualquer faixa razoável
   - Filtros por quartil selecionam os melhores 25% do universo restante
4. **Ranking** — ordena os aprovados e seleciona o Top 20
5. **Persistência** — salva lake incremental, históricos Parquet, carteira e
   datasets derivados
6. **ML em modo sombra** — gera previsões e performance sem trocar o ranking oficial
7. **Formatação e exportação** — gera Excel e JSON leve para o dashboard
8. **Publicação** — salva artefatos e publica o GitHub Pages

## Arquitetura

```
src/
├── scraper.py      → Fundsexplorer (Selenium) e Fundamentus (HTTP)
├── cleaner.py      → normalização de tipos
├── filters.py       → filtro fixo + quartil + auditoria de status
├── data_lake.py      → snapshots, manifesto e qualidade
├── dataset_builder.py → features e targets futuros
├── ml_models.py       → modelos em modo sombra
├── exporter.py        → JSON do dashboard
└── market_data.py     → indicadores via BCB e AwesomeAPI
```
