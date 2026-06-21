# Metodologia de Filtros

## Por que duas camadas?

Filtros fixos sozinhos podem zerar o resultado em dias de mercado adverso (ex: nenhum FII com P/VP < 1.20). 
Filtros por quartil se adaptam: sempre selecionam os melhores 25% do universo elegível do dia, garantindo resultado consistente.

## Camada 1 — Filtros Fixos (FIIs)

| Critério | Valor mínimo |
|---|---|
| Dividend Yield | configurável em `config.yaml` |
| Liquidez diária | configurável em `config.yaml` |
| Patrimônio líquido | configurável em `config.yaml` |

## Camada 2 — Filtros por Quartil (FIIs)

| Indicador | Corte |
|---|---|
| P/VP | ≤ Q25 (mais barato) |
| Dividend Yield | ≥ Q75 (maior renda) |
| Liquidez diária | ≥ Q75 (mais líquido) |
| Patrimônio líquido | ≥ Q75 (maior porte) |
| Volatilidade | ≤ Q75 (menos volátil) |

## Camada 1 — Filtros Fixos (Ações)

| Critério | Valor mínimo |
|---|---|
| Volume diário | configurável em `config.yaml` |
| Market Cap | configurável em `config.yaml` |
| Margem Líquida | > 0% |
| ROA | > 0% |
| Dividend Yield | configurável em `config.yaml` |

## Camada 2 — Filtros por Quartil (Ações)

| Indicador | Corte |
|---|---|
| Preço/VPA | ≤ Q25 |
| Preço/Lucro | ≤ Q25 |
| EV/EBIT | ≤ Q25 |
| EV/EBITDA | ≤ Q25 |
| Margem Líquida | ≥ Q75 |
| ROA | ≥ Q75 |
| RPL | ≥ Q75 |
| Dividend Yield | ≥ Q75 |

## Como ler a coluna "Status" nas Bases Completas

- `Rank #N` — está no Top N final, nesta posição
- `Aprovado (fora do Top N)` — passou em todos os filtros mas não coube no corte
- `Eliminado no filtro fixo: <motivo>` — reprovado na primeira camada
- `Eliminado no quartil: <motivo>` — passou nos fixos mas reprovado no quartil