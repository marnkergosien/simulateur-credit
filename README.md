# 🏦 Simulateur de crédit en Python

Un simulateur qui calcule et visualise le remboursement d'un crédit, comme le font les banques.

[![Ouvrir dans Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/marnkergosien/simulateur-credit/blob/main/simulateur_credit.ipynb)

## Fonctionnalités

- **Mensualité** d'un crédit à partir du montant, du taux annuel et de la durée
- **Coût total** du crédit (intérêts payés)
- **Tableau d'amortissement** mois par mois : intérêts, capital remboursé, capital restant dû
- **Graphique** de l'évolution des intérêts et du capital remboursé

## Exemples de résultats

| Crédit | Mensualité | Coût des intérêts |
|---|---|---|
| 10 000 € à 6 % sur 3 ans | 304,22 € | 951,92 € |
| 10 000 € à 6 % sur 5 ans | 193,33 € | 1 599,68 € |
| 200 000 € à 3,5 % sur 25 ans | 1 001,25 € | 100 374,14 € |

**Ce qu'on observe :** allonger la durée baisse la mensualité mais augmente fortement le coût total. Sur un prêt immobilier de 25 ans, environ 58 % de la première mensualité sert à payer des intérêts.

## Les maths derrière le projet

- **Intérêts composés** : Cₙ = C₀ × (1 + t)ⁿ
- **Actualisation** : valeur aujourd'hui d'une somme future, C₀ = Cₙ / (1 + t)ⁿ
- **Mensualité** : M = C × t / (1 − (1 + t)⁻ⁿ), avec t le taux mensuel et n le nombre de mois

## Outils utilisés

- Python
- Matplotlib (graphiques)
- Google Colab

## Utilisation

```python
mensualite(10000, 6, 3)    # mensualité
cout_credit(10000, 6, 3)   # coût total des intérêts
tableau(10000, 6, 3)       # tableau d'amortissement
graphique(200000, 3.5, 25) # graphique
```

## Auteur

Mathis — projet personnel réalisé dans le cadre de mon apprentissage des mathématiques financières et de la programmation.
