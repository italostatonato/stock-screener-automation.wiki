# Troubleshooting

## "ModuleNotFoundError: No module named 'src...'"
Falta o arquivo `src/__init__.py`. Confirme que existe e foi commitado (`git ls-files src/`).

## "Nenhum FII/Ação passou pelos filtros"
Os filtros por quartil têm fallback automático — se zerar, retorna o universo que passou nos filtros fixos. Se mesmo assim vier vazio, verifique os logs para ver quantos ativos passaram em cada filtro fixo.

## Erros de encoding (caracteres corrompidos tipo "Pre├ºo")
Edite arquivos sempre em UTF-8. Evite Notepad puro para arquivos com acentuação — prefira VS Code ou escreva via script Python com `encoding="utf-8"` explícito.

## GitHub Actions: "Repository not found" no push
Confira a URL remota (`git remote -v`) — geralmente é usuário ou nome do repo errado na URL com token.

## GitHub Actions: erro de permissão ao commitar workflow
O Personal Access Token precisa do scope `workflow` além de `repo`.

## Fundamentus: timeout ou indisponibilidade

O coletor de ações depende da tabela pública do Fundamentus. Se o log mostrar
`ConnectTimeout` ou `Falha ao ler a tabela pública de ações`, espere alguns
minutos e execute novamente **Actions → Weekly FII Screener → Run workflow**.

O pipeline não deve ser forçado a salvar um snapshot parcial. O deploy do
dashboard ainda pode concluir quando os testes passarem, preservando a última
versão válida do site.

## Dashboard mostra data antiga

Confira se `docs/data/index.json` inclui o snapshot mais recente. Em caso de
conflito, reconstrua o índice a partir dos arquivos `docs/data/YYYY-MM-DD.json`
e faça um novo deploy.
