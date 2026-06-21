# Fontes de Dados

| Dado | Fonte | Método |
|---|---|---|
| FIIs | [fundsexplorer.com.br/ranking](https://www.fundsexplorer.com.br/ranking) | Selenium (scraping) |
| Ações BR | [investsite.com.br/seleciona_acoes.php](https://www.investsite.com.br/seleciona_acoes.php) | Selenium + download Excel |
| IPCA, Selic, IGP-M | [Banco Central — API SGS](https://www.bcb.gov.br/) | REST API, gratuita, sem chave |
| Câmbio (USD, EUR, GBP) e BTC | [AwesomeAPI](https://docs.awesomeapi.com.br/) | REST API, gratuita, sem chave |

## Observações

- Scraping depende da estrutura HTML dos sites permanecer estável. Se os sites mudarem o layout, o `scraper.py` pode precisar de ajustes.
- APIs do BCB e AwesomeAPI são gratuitas e sem necessidade de cadastro/chave.