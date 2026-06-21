# Como Funciona

## Pipeline

1. **Coleta** — Selenium acessa Fundsexplorer (FIIs) e Investsite (Ações)
2. **Limpeza** — normaliza valores monetários, percentuais e inteiros (formato BR → numérico)
3. **Filtro em duas camadas**:
   - Filtros fixos eliminam ativos com dados ausentes ou fora de qualquer faixa razoável
   - Filtros por quartil selecionam os melhores 25% do universo restante
4. **Ranking** — ordena os aprovados e seleciona o Top 20
5. **Formatação** — gera Excel com formatação visual, gráficos e aba de auditoria
6. **Distribuição** — salva como artefato no GitHub e (localmente) copia para o OneDrive

## Arquitetura

```
src/
├── scraper.py      → coleta via Selenium
├── cleaner.py      → normalização de tipos
├── filters.py       → filtro fixo + quartil + auditoria de status
├── storage.py        → histórico e snapshot
├── formatter.py       → formatação Excel, abas extras, gráficos
└── market_data.py      → indicadores via API do BCB/AwesomeAPI
```