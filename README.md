# Pricer d'options : Black-Scholes, Monte Carlo et autocall

Projet personnel de pricing en Python (numpy, scipy, matplotlib), réalisé dans Google Colab.

👉 Notebook : [pricer_options.ipynb](pricer_options.ipynb)

## Méthode
- Prix d'un call et d'un put européens par la formule de Black-Scholes, vérifiés par la parité call-put
- Mêmes prix par Monte Carlo (100 000 simulations du prix final de l'action)
- Convergence en 1/√N et intervalle de confiance à 95 %
- Grecques (Delta, Gamma, Vega, Theta) par formules analytiques, vérifiées par différences finies
- Extension : pricing d'un autocall par simulation de l'indice année par année

Paramètres de base : S = 100, K = 100, T = 1 an, r = 3 %, σ = 20 %.

## Résultats

### Options européennes

| | Black-Scholes | Monte Carlo (100 000 simulations) |
|---|---|---|
| Call | 9,4134 | 9,4356 |
| Put | 6,4580 | 6,4575 |

Intervalle de confiance à 95 % du call : [9,35 ; 9,52]. Le prix Black-Scholes est bien dedans.

![Convergence Monte Carlo](images/convergence.png)

### Grecques

| | Call | Put |
|---|---|---|
| Delta | 0,5987 | -0,4013 |
| Gamma | 0,0193 | 0,0193 |
| Vega (1 point de vol) | 0,3867 | 0,3867 |
| Theta (1 jour) | -0,0147 | -0,0068 |

![Grecques](images/grecques.png)

### Autocall

Produit sur 5 ans, nominal 100, coupon de 6 % par an :
- chaque année, si l'indice est au moins à son niveau initial, le client est remboursé à 100 + 6 par année écoulée ;
- sinon, à 5 ans, il récupère 100 si l'indice n'a pas perdu plus de 40 % ;
- au-delà de 40 % de baisse, il subit toute la perte.

| | |
|---|---|
| Prix (200 000 simulations) | 96,93, IC à 95 % [96,85 ; 97,01] |
| Rappel dès la première année | 52 % |
| Perte en capital à 5 ans | 8 % |
| Remboursement moyen en cas de perte | 48,5 pour 100 investis |
| Coupon juste (prix = 100) | environ 8,6 % par an |

Les probabilités sont risque-neutres : elles servent à calculer un prix, pas à prévoir l'avenir.

| Volatilité | Prix avec coupon 6 % | Probabilité de perte | Coupon juste |
|---|---|---|---|
| 15 % | 99,89 | 2,8 % | 6,1 % |
| 20 % | 96,93 | 7,8 % | 8,6 % |
| 25 % | 93,63 | 12,9 % | 11,6 % |
| 30 % | 90,36 | 17,5 % | 14,7 % |

![Coupon juste selon la volatilité](images/autocall_coupon.png)

## Ce que j'en retiens
Au début je pensais qu'avec 10 000 fois plus de simulations, l'erreur serait divisée par 10 000. En fait elle est divisée par 100 environ, parce qu'elle baisse en 1/√N. Monte Carlo est donc lent, et pour un call ça ne sert pas à grand-chose puisqu'on a la formule. Par contre ça marche aussi pour un autocall, où le gain dépend de tout le parcours de l'indice.

Sur l'autocall, un gros coupon veut surtout dire plus de risque : quand la volatilité passe de 20 % à 30 %, le coupon juste passe de 8,6 % à 14,7 %, mais la probabilité de perte passe aussi de 8 % à 17,5 %. Et avec un coupon de 6 %, le produit vaut 96,93 alors que le client paie 100.

## Limites
- La volatilité est constante, alors qu'en vrai elle change selon le strike et la maturité (smile, skew). Ça compte pour la barrière à -40 %
- Pas de dividendes, ce qui sous-estime le coupon juste
- Taux constant, pas de frais, pas de risque de défaut de l'émetteur

## Pistes d'amélioration
- Ajouter les dividendes et un skew de volatilité
- Réduire la variance du Monte Carlo (variables antithétiques)
- Calculer les grecques de l'autocall
