# Dashboard

O dashboard público é o ponto de leitura do Radar Semanal. Ele carrega o
snapshot mais recente listado em `docs/data/index.json` e não processa dados
brutos no navegador.

## Abas

- **Visão geral:** KPIs, distribuição de score, ranking lado a lado e backtests.
- **FIIs e Ações:** Top 20 atual, preço, score e indicadores principais.
- **Recorrentes:** ativos que mais apareceram no histórico do Top 20.
- **Modelos ML:** comparação em modo sombra com o Score Top.
- **Indicadores:** mercado, macro, câmbio, cripto e benchmarks.
- **Score e Info:** metodologia, fontes e limitações.

## Como interpretar

O score é uma nota de triagem relativa ao universo coletado na execução. Ele
ajuda a ordenar oportunidades para análise; não determina que um ativo seja
barato, seguro ou uma recomendação de compra.

As séries de carteira usam snapshots reais registrados no histórico. Quando há
poucos pontos, o gráfico sinaliza a limitação em vez de inventar histórico.

## Atualização

O cabeçalho mostra o último snapshot e o intervalo de histórico. Se a fonte
pública de ações estiver indisponível, o site preserva a última versão válida
até uma nova execução bem-sucedida.
