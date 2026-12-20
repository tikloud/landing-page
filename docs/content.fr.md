# Contenu du site vitrine — français

**Français** | [English](content.md)

## Règles éditoriales

- Langue principale : **français** pour le public réunionnais ; chaque page et
  section a une version anglaise équivalente.
- Parler au client : applications, données, projets, équipes, exploitation
  managée. Ne pas mettre OpenStack, Keystone, Nova ou les clients Rust au centre
  du discours public.
- Le produit est **avant lancement** : ne jamais présenter la Console, les
  offres, tarifs, SLA, certifications ou disponibilités comme disponibles.
- Les capacités PaaS sont « prévues / en cours de définition » tant que le
  catalogue de lancement n'est pas validé dans la documentation globale Ti Kloud.
- Aucune affirmation de latence, disponibilité, souveraineté, économie ou
  conformité sans preuve/validation juridique.
- Ton calme, clair et concret ; pas de superlatifs ni de jargon marketing.
- Les textes ci-dessous sont un brief de rédaction. Les variantes avant/après
  lancement doivent être préparées et activées ensemble en FR et EN.

## Navigation

| Élément | Libellé FR | Cible |
|---|---|---|
| Marque | Ti Kloud | haut de page / accueil |
| Lien | Pourquoi Ti Kloud | `#pourquoi` |
| Lien | Offres | `#offres` (ou « La plateforme ») |
| Lien | Console | `#console` |
| Lien | Documentation | `#documentation` |
| Langue | `FR | EN` | bascule de langue, conserve la section |
| Action | `Rejoindre le lancement` / `Nous contacter` (avant lancement) · `Ouvrir la console` (après lancement) | destination réelle configurée ; console.tikloud.org uniquement une fois en ligne |

Sur mobile, navigation derrière un bouton accessible. Le sélecteur de langue
reste visible dans l'en-tête.

## 1. Accroche (hero)

**Surtitre :** `Cloud PaaS · La Réunion`

**Titre principal :** `Le cloud PaaS, pensé et opéré depuis La Réunion.`

**Texte de soutien :**

> Ti Kloud prépare une plateforme PaaS managée pour déployer et exploiter vos
> applications et vos données près de chez vous, avec une expérience en français
> et un accompagnement local.

**Appels à l'action :**

- Principal (avant lancement) : `Rejoindre la liste de lancement` → destination
  de contact/liste réelle (à configurer ; ne pas afficher de formulaire factice).
- Secondaire : `Découvrir la plateforme` → `#offres`.
- Après lancement : `Ouvrir la console` → `https://console.tikloud.org` et
  `Lire la documentation` → documentation Ti Kloud.

**Bandeau de statut (fait vérifié) :**

`Ti Kloud est en cours de préparation. La Console et les offres ne sont pas
encore disponibles.`

Ne pas afficher de compteur de clients, de logos ou de chiffres de performance
tant qu'ils ne sont pas réels et vérifiés.

## 2. Pourquoi Ti Kloud

Quatre cartes courtes.

### `Basé à La Réunion`

> Ti Kloud est pensé pour les organisations et les développeurs de La Réunion et
> de l'océan Indien : même fuseau horaire, même langue, un interlocuteur proche.

### `PaaS managé, pas infrastructure brute`

> Vous vous concentrez sur vos applications et vos données. Ti Kloud prend en
> charge la plateforme managée en dessous ; vous n'avez pas à exploiter OpenStack
> ni une infrastructure cloud brute.

### `Français et anglais`

> Le site, la Console, les e-mails et la documentation produit sont conçus dans
> les deux langues, avec le français par défaut.

### `Des opérations lisibles`

> Chaque déploiement ou action produit une opération suivable et une erreur
> compréhensible avec un identifiant de requête. La consommation et les quotas
> sont visibles dans la Console.

Ne pas promettre encore de SLA, de latence chiffrée, de certification ou
d'hébergement 100 % local sans validation dans les docs globales.

## 3. Offres prévues

**Titre :** `Ce que Ti Kloud prépare`

**Mention obligatoire :** `Offres en cours de définition — catalogue, limites et
tarifs seront annoncés avant le lancement.`

Cartes (capacités candidates, pas engagements commerciaux) :

- **Applications et conteneurs** — « Déployez et exploitez vos applications dans
  un environnement PaaS managé, sans gérer les serveurs sous-jacents. »
- **Bases de données managées** — « Utilisez des bases de données provisionnées
  et suivies par Ti Kloud, avec les informations de connexion dans la Console. »
- **Organisations et projets** — « Travaillez en équipe, isolez vos
  environnements et suivez vos quotas et votre consommation. »
- **Console web** — « Gérez vos organisations, projets et ressources depuis
  `console.tikloud.org`, en français ou en anglais. »

Si une capacité n'est finalement pas retenue avant le lancement, retirer la
carte des deux langues et des métadonnées. Ne pas afficher de prix, de noms
d'offres inventés ou de boutons « Essayer gratuitement » sans décision produit.

## 4. Comment ça marche

Quatre étapes simples :

1. **Créez votre compte Ti Kloud** et votre organisation.
2. **Créez un projet** pour votre application ou votre équipe.
3. **Déployez et configurez** vos applications et bases de données depuis la
   Console.
4. **Suivez vos opérations, quotas et consommations** au même endroit.

Phrase de clôture : « L'infrastructure est exploitée par Ti Kloud ; vous pilotez
votre produit. »

## 5. Console

**Badge :** `Conception — pas encore disponible`

**Titre :** `Votre espace de travail Ti Kloud`

**Texte :**

> La Console Ti Kloud (`console.tikloud.org`) réunira la gestion de vos
> organisations, membres, projets et ressources PaaS. Elle sera accessible en
> français et en anglais, avec des parcours pensés pour les équipes et un suivi
> clair des opérations.

**Liens (phase conception) :**

- `Découvrir la conception de la Console` →
  <https://github.com/tikloud/console>
- Une fois `console.tikloud.org` en ligne uniquement : bouton principal
  `Ouvrir la console`.

Ne pas afficher de captures d'écran inventées ni de bouton « Se connecter » vers
une Console indisponible.

## 6. Développeurs et documentation

**Titre :** `Pour les équipes techniques`

**Texte :**

> La plateforme Ti Kloud s'appuie sur des briques d'ingénierie ouvertes et sur
> OpenStack en interne. La documentation globale décrit le produit, la
> plateforme, la sécurité et les dépôts techniques.

**Liens :**

- `Documentation Ti Kloud` → <https://github.com/tikloud/tikloud#documentation>
- `Documentation technique de la plateforme` → <https://github.com/tikloud/tikloud/blob/main/docs/architecture.md>
- Éventuellement `GitHub Ti Kloud` → <https://github.com/tikloud>

Ne pas présenter les clients Rust OpenStack comme le produit vendu aux clients.

## 7. Questions fréquentes

- **Où Ti Kloud est-il basé ?** À La Réunion. Les détails d'hébergement, de
  sauvegarde et de localisation des données seront publiés avant le lancement.
- **Est-ce OpenStack ?** Ti Kloud s'appuie sur OpenStack en interne, mais vous
  utilisez une plateforme PaaS managée : vous n'avez pas à gérer OpenStack ni
  ses identifiants.
- **Quels services seront disponibles au lancement ?** Le catalogue est en cours
  de définition ; les offres, limites et conditions seront annoncées avant
  l'ouverture.
- **Quels sont les tarifs ?** Aucun tarif n'est annoncé pour le moment. La
  facturation dans la Console est prévue dans une phase ultérieure.
- **En quelles langues ?** Le site et la Console sont prévus en français
  (langue par défaut) et en anglais.
- **Comment être informé du lancement ?** Rejoignez la liste de lancement /
  contactez-nous via la destination publiée sur cette page lorsqu'elle est
  disponible.

Chaque réponse doit rester vraie après lancement ; réviser la FAQ aux mêmes
dates que les docs globales.

## 8. Contact / liste de lancement

- Formulaire : email (+ consentement politique de confidentialité, éventuel
  besoin/utilisation) — **uniquement** une fois le backend et la politique de
  confidentialité prêts.
- Alternative : adresse e-mail de contact publiée.
- Message de succès et e-mail de confirmation bilingues.
- Aucune base de contacts fictive, aucun formulaire factice.

## 9. Pied de page

- `© 2026 Ti Kloud`
- `Ti Kloud est un projet indépendant et n'est pas un projet OpenStack officiel.`
- `OpenStack est une marque déposée de l'OpenInfra Foundation.`
- Liens : mentions légales, politique de confidentialité, contact, documentation
  (à publier avant mise en ligne).
- Pas de newsletter/chat/widget tiers au lancement.

## Métadonnées et partage social

- **Titre FR :** `Ti Kloud — Cloud PaaS managé à La Réunion`
- **Meta description FR :** `Ti Kloud prépare un cloud PaaS managé basé à La
  Réunion : déployez et exploitez vos applications et données, en français et en
  anglais.`
- **Titre EN :** `Ti Kloud — Managed PaaS cloud from La Réunion`
- **Meta description EN :** `Ti Kloud is building a managed PaaS cloud based in
  La Réunion: deploy and operate your applications and data, in French and
  English.`
- **Open Graph :** titre/description localisés, image sociale 1200×630 avec
  texte lisible et alternative ; URL canonique localisée + `hreflang` FR/EN.

## Variantes avant / après lancement

| Élément | Avant lancement | Après lancement |
|---|---|---|
| CTA principal | `Rejoindre la liste de lancement` (si destination réelle) | `Ouvrir la console` → `https://console.tikloud.org` |
| Bandeau statut | « en cours de préparation » | Retirer ou remplacer par la disponibilité réelle |
| Section Console | Badge conception + lien docs | Lien Console + fonctionnalités réellement disponibles |
| Offres | « en cours de définition » | Catalogue/limites réels, tarifs si annoncés |
| FAQ tarifs | « aucun tarif annoncé » | Réponse alignée sur l'offre réelle |

## À ne pas écrire

- « Fournisseur cloud souverain certifié », « 100 % souverain » ou toute
  revendication de souveraineté non étayée juridiquement/techniquement.
- « Certifié RGPD », « ISO 27001 », « HDS », « SOC 2 » sans certification réelle.
- « Alternative officielle à Horizon », « projet OpenStack officiel ».
- « Gratuit », « sans limite », « SLA 99,99 % » ou disponibilité multi-régions.
- « API compatible OpenStack » pour l'offre client (le PaaS cache OpenStack).
- Des noms de clients, témoignages ou logos fictifs.
