# Liais — Plugin Claude & Antigravity

Connecte le serveur MCP **[Liais](https://liais.fr)** (`https://liais.fr/mcp`, Streamable HTTP + OAuth 2.1) à **Claude Code, Claude Cowork, Claude Desktop/Web, ChatGPT et Antigravity**, avec deux skills métier prêtes à l'emploi sur Paris et la Petite Couronne (`75`, `92`, `93`, `94`) :

- **`liais-pro-agence`** *(Professionnels de l'immobilier)* — géolocalisation des biens concurrents autour d'une adresse, diagnostic des mandats qui bloquent + plan d'action Loi ALUR, et études vendeurs M4 / BDNB / DVF.
- **`liais-chasseur`** *(Acquéreurs)* — brief quotidien sur vos veilles sauvegardées, baisses de prix, audit M4/DVF et comparatif de vos favoris.

## Installation rapide

### Claude Code / Claude Cowork (Plugin officiel)

```bash
/plugin marketplace add fmassot/liais-plugin
/plugin install liais@liais-plugin
```

Commandes disponibles dès l'installation :
- `/liais:autour 15 rue Trousseau 75011` — 5 biens en vente géolocalisés les plus proches
- `/liais:diagnostic Les Enfants Rouges` — biens qui bloquent et plan d'action chiffré pour accélérer la vente
- `/liais:etude 42 rue de Bretagne 75003, 68m², vendeur 980k` — étude vendeur M4 + BDNB + DVF + Loi ALUR
- `/liais:chasseur` — brief acheteur quotidien sur vos veilles et favoris

### Claude Web / Desktop & ChatGPT (Connecteur distant)

1. Ouvrez **Paramètres → Connecteurs → Ajouter un connecteur personnalisé** (ou **Apps & Connecteurs** dans ChatGPT).
2. Collez l'URL : `https://liais.fr/mcp`
3. Validez la connexion OAuth en 1 clic avec votre compte Google Liais (aucune clé API à copier).

### Antigravity

```bash
agy plugin install https://github.com/fmassot/liais-plugin
```

## Outils MCP inclus (`https://liais.fr/mcp`)

- `estimate_property` — estimation parcellaire M4 (DVF + BDNB + DPE) et actes notariés de l'immeuble
- `search_listings` — recherche filtrée par `watch_name`, `polygon` exact, code postal, agence ou critères libres
- `search_agencies` — annuaire des agences résidentielles locales indépendantes
- `get_market_stats` — prix médians au m² Paris & Petite Couronne
- `list_my_watches` — vos recherches sauvegardées et polygones exacts
- `check_new_matches` — nouveautés du jour, baisses de prix et biens non vus
- `get_my_favorites` — vos favoris et shortlist enrichis en direct (statut actif / vendu, baisse de prix)

Documentation complète : [liais.fr/pro](https://liais.fr/pro) · [liais.fr/doc](https://liais.fr/doc)
