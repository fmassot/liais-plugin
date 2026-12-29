---
description: Diagnostiquer les biens d'une agence qui risquent de stagner et proposer un plan d'action chiffré pour accélérer la vente
argument-hint: "<nom de l'agence, ex: Les Enfants Rouges>"
---

Utilise la skill `liais-pro-agence` et les outils MCP `liais` (`search_listings` avec le filtre dédié `agency` sur les biens actifs et `status: "inactive"` / `sort: "removed_desc"` sur les retraits récents, `search_agencies` avec `include_stats: true`, `get_market_stats`, et `get_listing` par `id` ou `url` pour inspecter les biens clés) pour auditer le portefeuille de l'agence : $ARGUMENTS

Identifie les 3 à 5 appartements/maisons résidentiels les plus exposés au risque de blocage (surcote M4, DPE F/G, durée en ligne `days_on_market` — en écartant les anomalies > +60 % M4 ou non résidentielles), rappelle la distinction FAI / net vendeur (Loi ALUR) sans inventer de chiffre, et propose pour chacun un prix cible réaliste et un argumentaire vendeur concret.
