# Modelos ML

Os modelos rodam em **modo sombra**: geram previsões e métricas, mas não
substituem automaticamente o Score Top usado no ranking oficial.

## Modelos comparados

- Score Top (baseline)
- Ridge Regression
- Random Forest
- Extra Trees
- XGBoost
- LightGBM
- CatBoost
- Ensemble

## Horizontes

O horizonte operacional atual é 7d. A validação estratégica de 30d continua
sendo acompanhada para observar a qualidade das previsões em um prazo maior.
Esses horizontes não devem ser misturados ao interpretar confiança e retorno
esperado.

## Métricas

- retorno médio do Top 20;
- hit rate;
- Spearman IC;
- alpha contra o Score Top;
- janelas válidas e maturidade.

Enquanto houver poucas janelas válidas, o status pode aparecer como
**Aquecendo**. Retornos projetados são experimentais e podem ter outliers,
especialmente em ativos de baixa cotação.

## Critério futuro para promoção

Um modelo só deve virar candidato a líder após superar o Score Top com
consistência, alpha positivo, estabilidade e histórico suficiente em mais de
um ciclo de mercado.
