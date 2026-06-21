# Stock Screener Automation — Wiki

Screener automático de FIIs e Ações brasileiras, com filtro adaptativo por quartis, rodando diariamente via GitHub Actions.

## 📑 Páginas

- [[Como Funciona]]
- [[Metodologia de Filtros]]
- [[Configuração (config.yaml)]]
- [[Fontes de Dados]]
- [[Como Rodar Localmente]]
- [[Troubleshooting]]

## 🚀 Visão Geral

O projeto coleta dados de FIIs (Fundsexplorer) e Ações BR (Investsite), aplica um filtro em duas camadas (fixo + quartil móvel), e gera um Excel formatado com:

- **Recomendações** — Top 20 FIIs e Top 20 Ações
- **Indicadores** — IPCA, Selic, IGP-M, câmbio
- **Premissas** — metodologia e critérios usados
- **Bases Completas** — todos os ativos com status de elegibilidade
- **Gráficos** — distribuições visuais dos indicadores-chave

## ⏰ Execução

Roda automaticamente todo dia útil às 09:00 BRT via GitHub Actions. Também pode ser disparado manualmente em **Actions → Daily FII Screener → Run workflow**.

## 📥 Onde pegar o resultado

- **Artefato no GitHub**: aba Actions → última execução → seção Artifacts
- **OneDrive local** (apenas quando rodado localmente): `Tabelas Acoes/Recomendacoes/`