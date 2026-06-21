# Como Rodar Localmente

## Pré-requisitos

```bash
git clone https://github.com/italostatonato/stock-screener-automation.git
cd stock-screener-automation
pip install -r requirements.txt
```

## Executar

```bash
python main.py
```

## O que esperar

- Demora ~2-3 minutos (Selenium navega nos dois sites)
- Gera Excel em `data/output/Top20_Ranking_YYYY-MM-DD.xlsx`
- Atualiza históricos em `data/old/`
- Copia automaticamente para a pasta configurada em `onedrive_output_dir`
- Logs salvos em `logs/YYYY-MM-DD.log`