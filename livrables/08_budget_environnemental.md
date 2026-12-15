# Budget environnemental & Hébergement (Petcare)

## 1. Budget environnemental (seuils max)

Seuils fixés dès la conception sur l'UF (*uploader et consulter une photo d'ordonnance*) et contrôlés en CI (modèle `heavy-ops`).

| Indicateur | Seuil cible | Contrôle |
| :--- | :--- | :--- |
| Score EcoIndex | **≥ 70 (B)** | EcoIndex / GreenIT-Analysis |
| Poids / page | **< 500 Ko** | Lighthouse CI |
| Photo d'ordonnance | **< 300–500 Ko** *(vs 5–8 Mo)* | Compression serveur à l'upload |
| Requêtes / écran | **< 20** | Lighthouse CI |
| Taille du DOM | **< 800 éléments** | Lighthouse CI |
| GES / eau par UF | **< 1,60 gCO₂e** / **< 2,40 cl** | Formule EcoIndex |
| Stockage / utilisateur | **< 5 Mo** | Purge / archivage auto |

**Arbitrages :** compression auto obligatoire à l'upload, lazy loading + cache HTTP, pas de polling auto ni de scripts/animations lourds.

## 2. Comparatif hébergeurs (PUE / WUE / CUE)

| Hébergeur | Zone | PUE | WUE (L/kWh) | CUE / Mix | Remarque |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **Infomaniak** *(Retenu)* | Suisse | **≤ 1,10** | **0,00** | ~0,03 (100 % renouv.) | Free cooling air, chaleur valorisée, RGPD. |
| **Scaleway** *(Plan B)* | France | **~1,15** | **~0,19** | ~0,06 (mix FR) | Très bon PUE en France (DC5). |
| **OVHcloud** | France | **~1,26** | **~0,30** | ~0,07 (mix FR) | Souverain FR, PUE/WUE un peu plus hauts. |
| **AWS** | FR / EMEA | **~1,15** | **~0,18** | Non publié par région | Moyennes globales, Cloud Act (hors UE). |

**Choix :** **Infomaniak** (plan B : **Scaleway**) — meilleur PUE, WUE nul, mix bas carbone, compatible Docker / NestJS / PostgreSQL.
