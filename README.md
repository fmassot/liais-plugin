# Liais — Plugin Claude, ChatGPT & Antigravity

Connecte le serveur MCP **[Liais](https://liais.fr)** (`https://liais.fr/mcp`, Streamable HTTP + OAuth 2.1 + MCP Apps `2026-01-26`) à **Claude Code, Claude Cowork, Claude Desktop/Web, ChatGPT et Antigravity**, avec deux skills métier prêtes à l'emploi sur Paris et la Petite Couronne (`75`, `92`, `93`, `94`) :

- **`liais-pro-agence`** *(Professionnels de l'immobilier)* — géolocalisation des biens concurrents autour d'une adresse, diagnostic des mandats qui bloquent avec statistiques d'enseigne, et études vendeurs partageables M4+ / DVF.
- **`liais-chasseur`** *(Acquéreurs)* — recherche à partir d'une simple phrase, avec carte, liste et alerte, brief quotidien sur vos veilles sauvegardées, baisses de prix, audit détaillé d'une annonce (`get_listing`) ou d'une adresse (`estimate_property`), et comparatif de vos favoris.

## Installation rapide

### Claude Code / Claude Cowork (Plugin officiel)

```bash
/plugin marketplace add fmassot/liais-plugin
/plugin install liais@liais-plugin
```

Commandes disponibles dès l'installation :
- `/liais:autour 15 rue Trousseau 75011` — 5 biens en vente géolocalisés les plus proches
- `/liais:diagnostic Les Enfants Rouges` — biens qui bloquent, stats portefeuille et plan d'action chiffré
- `/liais:etude 42 rue de Bretagne 75003, 68m², DPE D, vendeur 980k` — étude vendeur M4+ / DVF partageable (`/etude/:id`)
- `/liais:chercher 3 pièces, 2 chambres, lumineux, moins de 500 k€, secteur Chevaleret` — liste et carte des biens, lien pour les suivre sur Liais, et alerte si vous le souhaitez
- `/liais:chasseur` — brief acheteur quotidien sur vos veilles et favoris

### ChatGPT & Claude Web / Desktop

- **ChatGPT** : disponible directement dans le store **Apps & Connecteurs** sous le nom **Liais**, ou via connecteur personnalisé `https://liais.fr/mcp`.
- **Claude Web / Desktop** : **Paramètres → Connecteurs → Ajouter un connecteur personnalisé** → `https://liais.fr/mcp`, puis connexion OAuth en 1 clic.

### Antigravity

```bash
agy plugin install https://github.com/fmassot/liais-plugin
```

## Outils MCP inclus (`https://liais.fr/mcp`, 13 outils)

- `estimate_property` — étude de prix M4+ d'un appartement (net vendeur, fourchette, détail du calcul, ventes signées DVF, biens comparables autour, lien `/etude/:id` et `/vendre`)
- `get_study` — rouvre une étude de prix existante (`/etude/:id`)
- `set_study_visibility` — bascule une étude entre `private` et `public` avant partage client
- `search_listings` — recherche affichée en carte et en liste parmi les annonces actives ou retirées, par `place` (station, quartier, commune, rue), `home_type`, `bright`, `watch_name`, `polygon`, `arr`/`arrs` (75/92/93/94), `cp`, `agency` (incl. co-mandats `also_at`), `bbox`, `rooms`, `good_dpe`, `price_drop`, `below_market`, `new_only`, cycle de vie (`status`: `active` | `under_offer` | `sold` | `expired` | `inactive` | `all`, `removed_since`, `removed_before`) et tri (`deal`, `removed_desc`, etc.). Chaque bien porte un identifiant stable `id` (`lst_...`) et `days_on_market`.
- `create_alert` — enregistre la recherche et active son alerte, après l'accord de la personne
- `get_listing` — détail complet d'une annonce par identifiant stable `id` (`lst_...`) ou par `url` (galerie photos, analyse visuelle IA, co-mandats `also_at`, données immeuble BDNB, statut `active`/`under_offer`/`sold`/`expired`, `removed_at` et `days_on_market`)
- `search_agencies` — annuaire des agences résidentielles locales indépendantes, avec statistiques de portefeuille actif (`include_stats: true`)
- `get_market_stats` — prix médians au m² par arrondissement de Paris (1–20), département (75, 92, 93, 94) et commune de Petite Couronne (`dept`, `commune`)
- `list_my_watches` — vos recherches sauvegardées, polygones exacts et liens `/acheter?recherche=...`
- `check_new_matches` — nouveautés du jour, baisses de prix et biens non vus (avec `id` `lst_...` et `days_on_market`)
- `get_my_favorites` — vos favoris et shortlist enrichis en direct (`id`, statut `active` / `under_offer` / `sold` / `expired`, `removed_at`, `days_on_market`, baisse de prix)
- `prepare_visit` — propose des créneaux et rédige le message de demande de visite d'un bien (par `id` ou `url`), sans rien envoyer
- `request_visit` — envoie la demande de visite à l'agence (`via: "liais"`) ou note qu'elle est partie (`via: "me"`), après l'accord explicite de la personne sur le message montré par `prepare_visit`

Documentation complète (REST `GET /api/v1/listings/{id}` & MCP) : [liais.fr/pro](https://liais.fr/pro) · [liais.fr/doc](https://liais.fr/doc)
