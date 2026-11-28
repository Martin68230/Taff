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

## Situation de l'utilisateur (à respecter dans les recherches et les lettres)
- Études en cours (master Arts et Métiers 2024-2027), fin en juin 2027. TOEIC 905. Le CV complet arrivera après le choix du sujet de PFE (une mission de fin d'études manque encore : ne pas inventer, laisser un emplacement « PFE à compléter »).
- Contrat d'alternance possible jusqu'à début septembre, rompable avant si une offre est intéressante : indiquer une disponibilité « juin, ou plus tôt sous préavis » et ne pas présumer d'une date ferme dans les lettres.
- Les offres à démarrage en juin-septembre sont à privilégier ; signaler les offres qui exigent un démarrage plus tôt.

## Compétences : ne jamais affirmer ce qui n'est pas confirmé
- Confirmées : voir `competences_confirmees` dans data/profile.json (lean manufacturing et management en cours, etc.).
- `a_verifier` : n'apparaissent dans aucun CV ni lettre tant que l'utilisateur ne les a pas confirmées (souvent vues en cours sous un autre nom : AMDEC, MSP, plans d'expériences, QRQC).

## Langue et orthographe des documents
- CV et lettres : français si l'offre ou le pays est francophone, anglais pour tout le reste (Brésil et Amérique du Sud inclus). Jamais de portugais ou d'espagnol sans demande.
- Nom : Martin Barthelemy (sans accent). Entreprise de la mission en Inde : « Dwarka Jewel » (sans s). PFE : « à compléter » jusqu'à ce que l'utilisateur envoie le sujet.
