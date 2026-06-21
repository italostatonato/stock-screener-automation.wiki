# Configuração (config.yaml)

Todos os parâmetros do screener ficam centralizados em `config.yaml`, sem necessidade de mexer no código.

## Seções

### `paths`
Caminhos de input, output, histórico e logs. Inclui `onedrive_output_dir` para cópia local automática.

### `scraper`
URLs de coleta (Fundsexplorer e Investsite), timeouts e diretório de download.

### `filters`
Critérios fixos mínimos para FIIs. A subseção `acoes` contém os critérios fixos para Ações.

### `columns`
Mapeamento de quais colunas são percentuais, monetárias, inteiras ou float simples — usado pelo `cleaner.py` para normalização correta.

## Editando filtros

Para afrouxar ou apertar os critérios fixos, edite os valores em `filters:` e `filters: acoes:`. Os filtros por quartil são calculados automaticamente a cada execução e não precisam de ajuste manual.