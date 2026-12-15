# Bilan avant / après

Page de référence : le tableau de bord (`/`), page de l'unité fonctionnelle « consulter le tableau de bord et suivre les dossiers actifs ». Les mesures détaillées et leurs preuves sont dans `mesures/`.

## 1. Tableau avant / après

| | Avant (baseline) | Après (US05) | Évolution |
|---|---|---|---|
| EcoIndex | 77 (B) | 87 (A) | +10 points |
| Éléments DOM | 366 | 221 | -40 % |
| Requêtes | 26 | 4 | -85 % |
| Poids de page | 0,314 Mo | 0,062 Mo | -80 % |
| GES pour 1 000 visites | 1,46 kgCO2e | 1,26 kgCO2e | -14 % |
| Eau pour 1 000 visites | 21,9 l | 18,9 l | -14 % |

### Détail par action

| Action | Indicateur visé | Avant | Après |
|---|---|---|---|
| US01 Alléger l'interface | DOM | 366 | 220 |
| US02 Rafraîchissement manuel | Requêtes | 26 | 22 |
| US03 Chargement initial léger | Requêtes | 22 | 17 |
| US04 Pagination (page `/table`) | DOM / données de la liste | 254 / 145 Ko | 178 / 1 Ko |
| US05 Minification | Poids / requêtes | 0,302 Mo / 17 | 0,062 Mo / 4 |

## 2. Extrapolation annuelle

Les valeurs GES et eau viennent de la formule EcoIndex : GES = 2 + 2 × (50 − score) / 100 gCO2e par visite, eau = 3 + 3 × (50 − score) / 100 cl par visite. La valeur à 87 est calculée avec cette formule, comme celle de la baseline (77 → 1,46 g, identique au rapport EcoIndex).

**Hypothèse d'usage** (outil métier interne) : 50 utilisateurs, 10 consultations du tableau de bord par jour, 220 jours ouvrés par an, soit **110 000 visites par an**.

| | Avant | Après | Gain par an |
|---|---|---|---|
| GES | 160,6 kgCO2e | 138,6 kgCO2e | **22 kgCO2e** |
| Eau | 2 409 l | 2 079 l | **330 l** |

22 kgCO2e correspondent à environ 100 km en voiture thermique (facteur ADEME d'environ 0,22 kgCO2e/km).

**Gain non visible dans EcoIndex (US02)** : avant, la page relançait 4 requêtes toutes les 5 secondes. Sur une session de 30 minutes, cela représente 360 cycles, soit **1 440 requêtes évitées par session**. EcoIndex ne mesure qu'un seul chargement, ce gain n'est donc pas compté dans le tableau ci-dessus : l'économie réelle est plus élevée.

## 3. Limites

- **EcoIndex mesure un seul chargement de page** : il ne voit ni la durée de session, ni le rafraîchissement automatique, ni le cache.
- **L'usage est une hypothèse** : heavy-ops est un projet miroir sans vrais utilisateurs. Le résultat donne un ordre de grandeur, pas une valeur exacte.
- **Les mesures sont faites en local**, exposées par un tunnel Cloudflare pour EcoIndex. Le tunnel compresse les réponses, ce qui ne correspond pas forcément à un hébergement réel.
- **Le changement d'environnement à l'US05** : les mesures US01 à US04 sont sur le serveur de dev, l'US05 sur le build de production. Une partie du gain de l'US05 vient de ce passage au build.
- **EcoIndex ne couvre que l'usage** : la fabrication des terminaux et des serveurs, qui pèse le plus dans l'ACV, n'est pas mesurée ici.
