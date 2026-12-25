---
description: Préparer une étude vendeur complète et partageable (M4+, actes DVF, concurrence locale) avant un rendez-vous
argument-hint: "<adresse, surface et détails optionnels, ex: 42 rue de Bretagne 75003, 68m², DPE D, vendeur 980k>"
---

Utilise la skill `liais-pro-agence` et les outils MCP `liais` (`estimate_property`, `search_listings`, et `set_study_visibility` si l'utilisateur veut partager le lien) pour préparer une étude vendeur complète et chiffrée pour : $ARGUMENTS

Ne transmets à `estimate_property` que les faits donnés (`surface`, `floor`, `dpe`, `condition`, `exterior_m2`, `price`, `price_includes_fees`). Structure la réponse en 4 blocs concis prêts pour un rendez-vous mandat : (1) Juste prix net vendeur M4+ & détail du calcul, (2) Actes notariés DVF dans l'immeuble et autour, (3) Positionnement du prix envisagé (net vendeur vs FAI), (4) Concurrence active comparable + lien d'étude `study_url` (privée par défaut).
