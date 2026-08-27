# Configuração (config.yaml)

Todos os parâmetros do screener ficam centralizados em `config.yaml`, sem necessidade de mexer no código.

## Seções

### `paths`
Caminhos de input, output, histórico e logs. Inclui `onedrive_output_dir` para cópia local automática.

### `scraper`
URLs e timeouts de coleta. A fonte padrão de ações é `fundamentus`; `brapi`
continua disponível apenas como alternativa opcional que exige token de plano Pro.

### `filters`
Critérios fixos mínimos para FIIs. A subseção `acoes` contém os critérios fixos para Ações.

### `columns`
Mapeamento de quais colunas são percentuais, monetárias, inteiras ou float simples — usado pelo `cleaner.py` para normalização correta.

## Editando filtros

Para afrouxar ou apertar os critérios fixos, edite os valores em `filters:` e
`filters.acoes:`. Os filtros por quartil são calculados automaticamente a cada
execução e não precisam de ajuste manual.

## Variável opcional para entrega local

`SCREENER_EXCEL_OUTPUT_DIR` aponta para a pasta sincronizada que recebe o
Excel final quando o pipeline roda no computador local. Ela não deve ser
colocada no `config.yaml`, nos Secrets ou no repositório.
