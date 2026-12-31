# Services & Tech KVES — Portail central

Portail web **mobile-first**, sans dépendance externe et sans JavaScript, présentant les trois applications de **Services & Tech KVES** et renvoyant vers leurs URL applicatives vérifiées (et vers leurs vitrines dédiées lorsqu’elles existent).

Ce portail **complète** les vitrines individuelles existantes sans les remplacer ni modifier leurs dépôts.

## Structure

- `index.html` — Page principale sémantique (CSP stricte, lien d'évitement, `role`/`aria-*`).
- `style.css` — Feuille de style mobile-first (`320 px` à bureau), thèmes clair et sombre automatiques, contrastes lisibles, `prefers-reduced-motion`.
- `img/` — Logos et icônes locaux réutilisés depuis les dépôts officiels (`logo-kves.svg`, `logo-kves-symbole.svg`, `auto-manag.png`, `coach-mass.png`, `badgequest.png`).
- `.nojekyll` — Prêt pour un hébergement statique sans Jekyll (GitHub Pages **non activé** à ce stade).

## URL vérifiées (HTTP 200 le 30/12/2026)

| Produit | Vitrine (« Découvrir ») | Application (« Ouvrir l’application ») |
| --- | --- | --- |
| Auto-Manag KVES | https://darkangeldaoud.github.io/KVES-Auto-Manag-Vitrine/ | https://auto-manag-kves.github.io/Auto-Manag-KVES/ |
| Coach-Mass KVES | https://darkangeldaoud.github.io/KVES-Coach-Mass-Vitrine/ | https://coach-mass-kves.github.io/Coach-Mass-KVES/ |
| BadgeQuest KVES | Non publiée (vitrine dédiée absente) | https://darkangeldaoud.github.io/badgequest-offline/ |

## Déploiement

**GitHub Pages n’est pas activé** sur ce dépôt tant que le propriétaire n’a pas validé explicitement la mise en ligne.
