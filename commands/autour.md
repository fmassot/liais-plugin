---
description: Afficher les 5 biens en vente géolocalisés les plus proches autour d'une adresse (Paris & Petite Couronne)
argument-hint: "<adresse, ex: 15 rue Trousseau 75011>"
---

Utilise la skill `liais-pro-agence` et les outils MCP `liais` (`estimate_property`, `search_listings` et si besoin `get_listing`) pour afficher les **5 biens en vente géolocalisés les plus proches** autour de : $ARGUMENTS

Présente un tableau clair (adresse détectée, agence confrère et co-mandats, prix, surface, €/m², écart M4, DPE, lien `liais_listing_url`) suivi d'une synthèse marché de 2 lignes sur cette rue/micro-zone.
