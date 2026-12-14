# Liais — Plugin Antigravity

Connecte le serveur MCP **[Liais](https://liais.fr)** (`https://liais.fr/mcp`, Streamable HTTP + OAuth 2.1) à Antigravity et ajoute la skill **`liais-chasseur`** pour transformer votre agent en chasseur immobilier personnel sur Paris et la Petite Couronne.

## Installation rapide

```bash
agy plugin install https://github.com/fmassot/liais-plugin
```

À la première connexion au serveur MCP `liais`, Antigravity ouvre votre navigateur pour autoriser l'accès en 1 clic avec votre compte Google Liais (OAuth 2.1 + PKCE, aucune clé API à copier).

## Ce qui est inclus

- **Serveur MCP `liais`** (`https://liais.fr/mcp`) — 7 outils :
  - `list_my_watches` — vos recherches sauvegardées et polygones exacts
  - `check_new_matches` — nouveautés du jour, baisses de prix et biens non vus dans vos zones
  - `search_listings` — recherche filtrée par `watch_name`, `polygon` exact ou critères libres
  - `get_my_favorites` — vos favoris et shortlist enrichis en direct (statut actif / vendu, baisse de prix)
  - `estimate_property` — estimation parcellaire M4 (DVF + BDNB + DPE) et historique des ventes de l'immeuble
  - `search_agencies` — annuaire des agences résidentielles locales indépendantes
  - `get_market_stats` — prix médians au m² Paris & Petite Couronne
- **Skill `liais-chasseur`** — brief quotidien filtré, audit chiffré M4 + DVF avec marge de négociation, comparatif de vos favoris et suivi d'agences.

## Veille automatique chaque matin

Dans Antigravity, utilisez `/schedule` ou `/automation` pour recevoir un brief tous les matins à 7 h 30 (juste après le scraping de 7 h) :

> *« Tous les matins à 7 h 30, utilise la skill liais-chasseur pour vérifier mes nouveautés et baisses de prix sur Liais. S'il n'y a rien d'intéressant, dis-le en une ligne ; sinon présente-moi les 3 meilleures pistes. »*

Documentation complète : [liais.fr/doc](https://liais.fr/doc)
