# Sites qui bloquent la veille (relevé le 2026-11-30)

Les passages automatiques ne contournent aucun blocage : ils notent et passent au site suivant.

| Site | Ce qui est observé | Lisible ? |
|---|---|---|
| www.linkedin.com | 429 (trop de requêtes), puis 301 (redirection) | Non, pas de lecture des offres publiques |
| www.indeed.com, sg.indeed.com | 403 (refus), DNS sur certains sous-domaines | Non |
| au.indeed.com, mx.indeed.com | DNS ; br.indeed.com : 403 | Non |
| www.safran-group.com | 403 | Non |
| www.welcometothejungle.com | 403 | Non |
| JobTeaser (pistes Valeo, Forvia) | 404 (offres retirées) | Partiellement |
| myjob.mu (Maurice) | DNS | Non |
| careers.valeo.com | DNS | Non |
| Civiweb / mon-vie-via.businessfrance.fr | Navigateur headless OK, liste saturée (peu de nouveautés) | Oui |
| iagora.com | Lisible via navigateur (listes VIE Mexique, Brésil) ; certaines pages en 410 | Oui |
| jobs.appliedmaterials.com, builtinsingapore.com, jobs.tetrapak.com | Joignables depuis l'accès réseau complet | Oui |

Pour LinkedIn et Indeed, seule la session de l'utilisateur (Claude in Chrome, sur son ordinateur) peut lire les offres.

## Passage local du 2026-11-30 (navigateur interne de l'appli, Claude in Chrome non connecté)
- LinkedIn : lisible une fois l'utilisateur connecté lui-même dans le navigateur interne (sans session : page de connexion et 429). La recherche « IA » ignore `location=` : utiliser `geoId` (Singapour 102454443, Mexique 103323778, Brésil 106057199, Malaisie 106808692, Australie 101452733).
- sg.indeed.com : page « Security Check » Cloudflare (403) dès la première page, arrêt sans contournement.
