# Site vitrine Ti Kloud

[English](README.md) | **Français**

Site public de découverte pour **Ti Kloud**, fournisseur de cloud PaaS managé
basé à La Réunion. Le site présente Ti Kloud aux futurs clients et les oriente
vers la Console, la documentation ou une destination de contact/liste de
lancement réelle.

> **Statut : conception.** Ce dépôt contient uniquement de la documentation.
> Il n'existe encore ni code du site, ni framework, ni hébergement, ni nom de
> domaine, ni CI, ni déploiement. Le choix entre site statique et Topcoat + Axum
> reste ouvert.

## Objectif

- Expliquer Ti Kloud dans le langage du client : PaaS managé, basé à La Réunion,
  français d'abord et bilingue.
- Présenter les bénéfices et l'expérience PaaS prévus sans avancer
  d'affirmation non vérifiée sur le produit, les tarifs, les SLA, les
  certifications ou la disponibilité.
- Proposer un appel à l'action honnête selon l'étape de lancement :
  - avant lancement : contact / rejoindre la liste de lancement (uniquement
    lorsqu'une destination réelle existe) ;
  - après lancement : ouvrir `console.tikloud.org` et/ou la documentation.
- Proposer une expérience complète en **français** et en **anglais**, avec le
  français par défaut pour le public réunionnais.

## Ce que le site n'est pas

- Ce n'est pas une page SDK développeur : les clients Rust OpenStack sont la
  fondation interne de la plateforme, pas l'histoire produit de Ti Kloud.
- Ce n'est pas la Console et le site ne demande pas de connexion.
- Il n'expose pas de données clients, de détails internes de la plateforme ni
  d'affirmations non vérifiées.
- Il ne revendique aucune affiliation officielle OpenStack.

## Documentation

| Document | Contenu |
|---|---|
| [`docs/content.fr.md`](docs/content.fr.md) | Brief de contenu client en français (langue principale) |
| [`docs/content.md`](docs/content.md) | Brief de contenu client en anglais |
| [`docs/site-design.md`](docs/site-design.md) | Structure de page, wireframe, comportement bilingue, composants, responsive/direction visuelle et confidentialité |
| [`docs/accessibility-and-performance.md`](docs/accessibility-and-performance.md) | WCAG 2.2 AA, budgets de performance, SEO bilingue/hreflang, métadonnées sociales et vérification des liens |
| [`docs/hosting.md`](docs/hosting.md) | Décision ouverte d'hébergement/stack : site statique vs Topcoat + Axum, domaine `tikloud.org`, stratégie d'URL bilingue |
| [`docs/maintenance.md`](docs/maintenance.md) | Sources de vérité, déclencheurs de mise à jour et checklist avant publication |
| [`docs/decisions/0001-landing-page-scope.md`](docs/decisions/0001-landing-page-scope.md) | Décision de périmètre du site vitrine Ti Kloud |
| [`SECURITY.md`](SECURITY.md) | Signalement des vulnérabilités |

## Dépôts liés

| Dépôt | Relation |
|---|---|
| [`tikloud/tikloud`](https://github.com/tikloud/tikloud) | Documentation globale produit/plateforme/tenancy/sécurité Ti Kloud et source de vérité des faits produit publics |
| [`tikloud/console`](https://github.com/tikloud/console) | Conception canonique de la Console client sur `console.tikloud.org` |
| [`tikloud/openstack-*`](https://github.com/tikloud) | Fondation interne de clients Rust OpenStack ; documentation technique liée depuis les docs développeurs, pas vendue comme le produit |

## Pas encore inclus

- Code HTML, CSS, JavaScript ou Rust
- Logos, images, polices ou illustrations
- Configuration DNS/domaine, GitHub Pages ou serveur
- Endpoint de contact/liste de lancement, analytics ou fournisseur d'e-mail
- CI, Dependabot ou protection de branche

Ces éléments viendront après validation des faits produit, des textes et de la
[décision d'hébergement](docs/hosting.md).

## Licence

Apache-2.0. OpenStack est une marque déposée de l'OpenInfra Foundation. Ti Kloud
est un projet indépendant et n'est pas un projet OpenStack officiel.
