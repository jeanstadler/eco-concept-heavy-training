# Roadmap v2

Mise à jour de la roadmap sur 6 mois de `05_plan.md` : ce qui est atteint et ce qui a changé.

Objectif de départ : passer l'EcoIndex du tableau de bord de 77 à 90 ou plus.

## Jalons

| Période | Prévu (v1) | Statut | Résultat |
|---|---|---|---|
| Mois 1 | US01 Alléger l'interface, US02 Rafraîchissement manuel | Atteint | DOM 366 → 220, requêtes 26 → 22, EcoIndex 77 → 83 |
| Mois 2 et 3 | US03 Chargement initial léger, US04 Pagination | Atteint | Requêtes 22 → 17, liste des dossiers 145 Ko → 1 Ko |
| Mois 4 | US05 Minification et build de production, cache simple | Atteint en partie | Poids 0,302 → 0,062 Mo, EcoIndex 87. Cache non fait. |
| Mois 5 et 6 | Suivi dans le temps, budget d'éléments et de requêtes | Atteint (avancé) | CI Lighthouse (US06) : budget vérifié automatiquement à chaque PR |

## Re-priorisation

- **Ajouté : la CI Lighthouse (US06).** Le suivi « à la main » prévu aux mois 5 et 6 est remplacé par une vérification automatique à chaque PR. C'est plus fiable et ça ne demande plus d'effort.
- **Reporté : le cache.** Le gain ne se voit pas dans EcoIndex ni Lighthouse, qui mesurent un seul chargement. Il est repris dans les prochaines étapes.
- **Objectif 90 non atteint : 87 (A).** Le reste du score dépend surtout du nombre d'éléments affichés (221). Aller plus loin demanderait de retirer des fonctionnalités utiles du tableau de bord.

## Prochaines étapes

1. Mettre en place le cache des ressources statiques et des réponses API qui changent peu.
2. Faire valider le budget environnemental par l'équipe et le faire évoluer si besoin.
3. Refaire une mesure EcoIndex complète à chaque nouvelle fonctionnalité.
