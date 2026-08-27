# Fontes de Dados

| Dado | Fonte | Método |
|---|---|---|
| FIIs | [fundsexplorer.com.br/ranking](https://www.fundsexplorer.com.br/ranking) | Selenium (scraping) |
| Ações BR | [Fundamentus](https://www.fundamentus.com.br/resultado.php) | tabela pública por HTTP, sem chave |
| IPCA, Selic, IGP-M | [Banco Central — API SGS](https://www.bcb.gov.br/) | REST API, gratuita, sem chave |
| Câmbio (USD, EUR, GBP) e BTC | [AwesomeAPI](https://docs.awesomeapi.com.br/) | REST API, gratuita, sem chave |
| IBOV, IFIX e IMOB | [Yahoo Finance](https://finance.yahoo.com/) | biblioteca pública |

## Observações

- O Fundamentus é uma fonte pública: pode sofrer timeout ou indisponibilidade
  temporária. Nesse caso, o pipeline falha sem gravar snapshot parcial e deve
  ser executado novamente mais tarde.
- A coleta do Fundsexplorer depende da estrutura HTML permanecer estável. Se o
  site mudar o layout, o `scraper.py` pode precisar de ajustes.
- APIs do BCB e AwesomeAPI são gratuitas e sem necessidade de cadastro/chave.
