# Como Rodar Localmente

## Pré-requisitos

```bash
git clone https://github.com/italostatonato/stock-screener-automation.git
cd stock-screener-automation
python -m venv .venv
```

No Windows:

```powershell
.venv\Scripts\activate
pip install -r requirements.txt
```

## Executar

```bash
python main.py
```

## O que esperar

- A duração varia com as fontes públicas; FIIs usam Selenium e ações usam a
  tabela pública do Fundamentus.
- Gera Excel em `data/output/Top20_Ranking_YYYY-MM-DD.xlsx`
- Atualiza lake, históricos Parquet, carteira e JSON do dashboard.
- Copia o Excel apenas se `SCREENER_EXCEL_OUTPUT_DIR` estiver definido.
- Logs salvos em `logs/YYYY-MM-DD.log`

Depois da execução, rode:

```bash
python scripts/healthcheck_data.py
pytest tests/ -v
python -m http.server 8000 --directory docs
```

Abra `http://localhost:8000/` para ver o dashboard local.
