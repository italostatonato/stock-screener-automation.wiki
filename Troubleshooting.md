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