# Taff — recherche d'emploi à l'étranger

Outil perso (mode rapide). Pas d'API : toute l'IA passe par Claude (Claude Code ou claude.ai).
Profil : français natif, anglais B2 (TOEIC). Cible : offres à l'étranger, VIE/VIA inclus.

## Structure
- `app/` : tableau de bord PWA statique (HTML/JS, données en localStorage, import/export JSON). À servir avec `python3 -m http.server` à la racine puis ouvrir `/app/`.
- `data/offers.json` : offres trouvées (tableau JSON, schéma ci-dessous). Chargé au démarrage par l'appli.
- `data/profile.json`, `dossiers/<entreprise>-<poste>/` : CV et lettres générés.

## Quand l'utilisateur demande de chercher des offres
1. Lire le CV (profil) et les critères (pays, salaire, titres, types, remote, langues).
2. Chercher avec WebSearch/WebFetch : agrégateurs (Adzuna, Jooble), EURES, Business France (VIE/VIA), sites d'entreprise. LinkedIn/JobTeaser : seulement via la session du navigateur de l'utilisateur (Claude in Chrome), jamais avec ses identifiants, en faible volume. Ne retenir que des offres dont la page a été lue.
3. Écrire dans `data/offers.json` : id, title, company, country, city, url, source, type, salaryMin, salaryMax, currency, remote, lang, postedAt, score (0-100), scoreWhy, missing[]. Dédoublonner par url.

## Candidatures
- CV adapté au format du pays, lettre 250-300 mots, rédigés avec la skill `ecriture-humaine`. Ne rien inventer hors du CV.
- Relance : 14 jours après l'envoi (réglable), jamais 7.
- Sauvegarder dans `dossiers/`.

## Règles
- Rien d'inventé : une offre sans page lue n'est pas listée. Salaire absent = 0, pas d'estimation.
- Données personnelles (CV) : jamais envoyées à un service tiers.
