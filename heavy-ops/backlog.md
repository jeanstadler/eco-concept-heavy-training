# Backlog heavy-ops (v2)

## Contexte du projet

Le projet represente un outil interne avec login, dashboard, table volumineuse, analytics et parametres.

Unite fonctionnelle : consulter le tableau de bord et suivre les dossiers actifs.

Point de depart (baseline, tableau de bord) : EcoIndex 77 (B), 366 elements DOM, 26 requetes, 0,314 Mo.

## Vue d ensemble

| US | Titre | Priorite | Statut | Lien |
|---|---|---|---|---|
| US01 | Alleger l interface | Haute | Fait | commit `4d7b70a` |
| US02 | Rafraichissement manuel | Haute | Fait | commit `55608ff` |
| US03 | Chargement initial leger | Moyenne | Fait | commit `def81d5` |
| US04 | Pagination et detail a la demande | Moyenne | Fait | commit `86196a6` |
| US05 | Minification du JS et du CSS | Moyenne | Fait | commit `6a2e699` |
| US06 | CI Lighthouse et budget environnemental | Haute | Fait | PR #1 et #2 |

## User story 1 - Alleger l interface

- Contexte: En tant qu utilisateur du tableau de bord, je veux une vue qui n affiche que les informations essentielles, afin de reduire le nombre d elements charges et d ameliorer la lisibilite.
- Objectif: reduire d au moins 30 % le nombre d elements affiches sur le tableau de bord.
- Bonne pratique d eco-conception ciblee: garder une interface lisible, retirer les widgets secondaires.
- KPI associe: nombre d elements DOM, score EcoIndex.
- Repo ou ecran concerne: tableau de bord (`/`), `frontend/src/OpsApp.tsx`.
- Critere de reussite: DOM inferieur a 250 elements. Resultat : 366 -> 220, EcoIndex 77 -> 83 (B -> A).
- Niveau de priorite: haute.
- Statut: fait (commit `4d7b70a`, mesures dans `livrables/mesures/us01_alleger_interface/`).

## User story 2 - Rafraichissement manuel

- Contexte: En tant qu utilisateur regulier, je veux que la page ne se recharge pas automatiquement toutes les 5 secondes, afin d eviter des appels reseau repetes et inutiles.
- Objectif: supprimer le polling automatique et le remplacer par un bouton de rafraichissement.
- Bonne pratique d eco-conception ciblee: limiter les rafraichissements automatiques.
- KPI associe: nombre de requetes, Lighthouse Performance.
- Repo ou ecran concerne: tableau de bord (`/`), `frontend/src/OpsApp.tsx`.
- Critere de reussite: aucune requete automatique pendant la session. Resultat : requetes 26 -> 22, Lighthouse 88 -> 100, 1 440 requetes evitees sur une session de 30 min.
- Niveau de priorite: haute.
- Statut: fait (commit `55608ff`, mesures dans `livrables/mesures/us02_reduire_rafraichissement/`).

## User story 3 - Chargement initial leger

- Contexte: En tant qu utilisateur du tableau de bord, je veux que la page charge uniquement les donnees utiles au premier affichage, afin que l ouverture soit plus legere.
- Objectif: un seul appel API au demarrage au lieu de 4.
- Bonne pratique d eco-conception ciblee: charger seulement le necessaire.
- KPI associe: nombre de requetes au chargement.
- Repo ou ecran concerne: tableau de bord (`/`), endpoints `/api/dashboard`, `/api/records`, `/api/analytics`, `/api/settings`.
- Critere de reussite: seul `/api/dashboard` est appele a l ouverture. Resultat : requetes 22 -> 17, EcoIndex 83 -> 84.
- Niveau de priorite: moyenne.
- Statut: fait (commit `def81d5`, mesures dans `livrables/mesures/us03_chargement_initial_leger/`).

## User story 4 - Pagination et detail a la demande

- Contexte: En tant qu utilisateur qui consulte les dossiers, je veux une liste paginee dont les notes et l historique se chargent a l ouverture d un dossier, afin de ne pas charger toute la base des le depart.
- Objectif: ne plus envoyer les 180 dossiers complets a l affichage de la liste.
- Bonne pratique d eco-conception ciblee: paginer les longues listes, charger les details a la demande.
- KPI associe: poids de la reponse `/api/records`, nombre d elements DOM.
- Repo ou ecran concerne: page Dossiers (`/table`), endpoints `/api/records` et `/api/records/:id`.
- Critere de reussite: 10 dossiers par page, reponse de la liste inferieure a 10 Ko. Resultat : 145 Ko -> 1 Ko, DOM 254 -> 178, EcoIndex 83 -> 85.
- Niveau de priorite: moyenne.
- Statut: fait (commit `86196a6`, mesures dans `livrables/mesures/us04_pagination_detail_demande/`).

## User story 5 - Minification du JS et du CSS

- Contexte: En tant qu utilisateur, je veux que le JavaScript et le CSS soient minifies et debarrasses du code inutile, afin de reduire le poids du code a charger.
- Objectif: servir le build de production au lieu du serveur de dev.
- Bonne pratique d eco-conception ciblee: minifier et compresser le code.
- KPI associe: poids de page, nombre de requetes.
- Repo ou ecran concerne: toute l application, `frontend/vite.config.ts`.
- Critere de reussite: poids de page inferieur a 0,1 Mo. Resultat : 0,302 -> 0,062 Mo, requetes 17 -> 4, EcoIndex 84 -> 87.
- Niveau de priorite: moyenne.
- Statut: fait (commit `6a2e699`, mesures dans `livrables/mesures/us05_minification/`).

## User story 6 - CI Lighthouse et budget environnemental

- Contexte: En tant que developpeur, je veux que chaque pull request soit mesuree automatiquement, afin d empecher une regression environnementale de passer inapercue.
- Objectif: bloquer toute PR qui depasse le budget environnemental.
- Bonne pratique d eco-conception ciblee: mesurer avant et apres, fixer un budget environnemental.
- KPI associe: poids transfere, nombre de requetes, nombre d elements DOM (mesures par Lighthouse CI).
- Repo ou ecran concerne: `.github/workflows/lighthouse-ci.yml`, `heavy-ops/lighthouserc.json`, pages `/` et `/table`.
- Critere de reussite: la CI echoue si poids > 100 Ko, requetes > 10 ou DOM > 250. Resultat : `/` 64 Ko, 4 requetes, 213 DOM ; `/table` 67 Ko, 6 requetes, 168 DOM.
- Niveau de priorite: haute.
- Statut: fait (PR #1 et #2).
