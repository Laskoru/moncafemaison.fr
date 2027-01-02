# Playbook de création d'article — Mon Café Maison

Ce document décrit comment rédiger un nouvel article pour ce site (comparatifs
et conseils d'achat autour du café à la maison). Il est suivi par la routine
automatique **et** peut être utilisé à la main.

## Objectif d'une exécution

Créer **1 seul nouvel article**, **en brouillon** (`draft: true`), puis commiter
et pousser sur `main`. Les brouillons ne sont PAS visibles en ligne : un process
local ajoute les images (couverture + produit) et publie ensuite. Laisse
toujours 1 produit à ASIN réel pour qu'il puisse finir le travail.

### Format éditorial : guide → recherche → un seul choix

Chaque article est un **vrai guide d'achat**, pas un duel entre deux fiches
produit. Il se termine par UN SEUL produit recommandé, pas deux. La page se lit
dans cet ordre (la recherche et le produit sont ajoutés automatiquement par le
site, tu n'as rien à écrire pour eux) :

1. Le corps de l'article : ce qui compte, les critères à vérifier avant
   d'acheter, comment choisir selon son usage. C'est la partie que tu écris.
2. Un lien « Voir « *mot-clé* » sur Amazon » généré automatiquement à partir de
   `keywords[0]` — un lien de recherche, jamais mort, pour qui veut comparer
   lui-même les modèles du moment.
3. Le bloc « Notre choix » : le produit unique du frontmatter, avec son image,
   sa note réelle et son prix.

Pourquoi un seul produit et pas deux : un ASIN unique divise par deux le risque
de rupture de stock, élimine le problème d'écart de prix entre deux produits,
et le lien de recherche du point 2 fait déjà le travail de comparaison — sans
jamais devenir obsolète, contrairement à une fiche produit précise.

### Pourquoi un seul article (et pas plus)

Le site publie **délibérément peu : 1 article par semaine maximum** (voir
« Rythme et preuves d'expérience » plus bas). La
fréquence de publication n'est pas un critère de classement Google, et un
volume élevé sur un domaine récent relève au contraire du « scaled content
abuse » que Google sanctionne depuis 2024.

La consigne est donc claire : **prends tout le temps nécessaire pour un seul
article vraiment bon** plutôt que d'en produire plusieurs corrects. Un article
de plus ne fera jamais gagner de positions ; un article médiocre peut en faire
perdre.

## Étapes

1. **Choisir le sujet.** Ouvre `CONTENT_IDEAS.md`, prends la première idée non
   cochée (`- [ ]`). Vérifie qu'aucun fichier de `src/content/articles/` ne
   traite déjà le sujet. Coche l'idée (`- [x]`).
2. **Rédiger** dans `src/content/articles/<slug>.md` (slug kebab-case sans accents).
3. **Trouver les produits Amazon** (voir règle critique).
4. **Mailler en interne** : lier 2 à 3 articles existants, et ajouter au moins
   2 liens entrants vers le nouvel article depuis des articles existants (voir plus bas).
5. **Renseigner l'indication de couverture** (voir règle images).
6. **Commiter et pousser** sur `main`.

## Maillage interne (à ne pas négliger)

Chaque nouvel article doit citer et lier **2 à 3 articles existants** du site,
avec un lien markdown vers `/articles/<slug>/` et une ancre naturelle intégrée
à une phrase (pas de « cliquez ici »). Exemple :

```md
La qualité de la mouture compte autant que la machine : voir notre comparatif des
[moulins à café électriques](/articles/meilleur-moulin-cafe-electrique/).
```

Et dans l'autre sens : **chaque nouvel article reçoit au moins 2 liens entrants**
depuis des articles existants pertinents. Ajoute une phrase naturelle dans le
texte de ces articles (jamais un bloc « À lire aussi » en vrac), puis vérifie
avant de commiter :

```bash
grep -l "/articles/<slug>/" src/content/articles/*.md | grep -v "<slug>.md"
```

La commande doit lister au moins 2 fichiers. Pour contrôler tout le site d'un coup :

```bash
for f in src/content/articles/*.md; do s=$(basename $f .md); \
  echo "$(grep -l "/articles/$s/" src/content/articles/*.md | grep -v "/$s.md" | wc -l) $s"; \
done | sort -n | head
```

C'est l'un des rares leviers SEO entièrement sous notre contrôle : il fait
circuler l'autorité entre les pages et aide Google à comprendre la structure
thématique du site. Pense aussi aux pages outils (`/calculateur-dosage-cafe/`,
`/methodes-cafe/`, `/durete-eau-cafe/`) et aux guides (`/guides/<slug>/`).

## Rythme et preuves d'expérience

- **1 article par semaine au maximum.** La fréquence n'est pas un critère de
  classement ; un volume élevé sur un domaine récent ressemble à du contenu à
  la chaîne.
- **Mettre à jour plutôt que publier moyen.** Avant d'écrire un nouvel article,
  regarde si un article existant ne mérite pas plutôt une vraie mise à jour
  (Search Console : pages avec des impressions mais une position au-delà de 10).
  Une mise à jour sur le fond passe `updatedDate` à la date du jour.
- **Aucune expérience inventée.** Pas de « j'ai testé », « après trois semaines
  d'utilisation », « chez moi », ni de bio d'auteur enjolivée. Le site n'a pas
  de banc d'essai et l'assume (voir la page À propos).
- **Sources.** 2 à 4 sources fiables dans `sources` : organismes (SCA, NCA),
  notices et pages officielles des fabricants, études publiées, Service-Public,
  DGCCRF. Jamais un blog concurrent, une fiche marchande ou un comparatif
  sponsorisé. Un chiffre non confirmé est retiré ou présenté comme un ordre de
  grandeur.
- **Pas de notes Amazon.** Ni étoiles ni nombre d'avis (contrat Partenaires :
  seulement via l'API officielle, `siteConfig.amazon.showRatings: false`).
- **Ce qu'Hugo peut ajouter à la main, sans rien inventer :** ses propres
  photos (matériel réellement possédé), une mesure qu'il a vraiment faite
  (temps de mouture, volume d'une verseuse, poids d'une cuillère), une capture
  d'une notice ou d'une fiche fabricant, une correction signalée par un
  lecteur. Uniquement du vécu réel, daté, et sans généraliser.

## Titre : inclure l'année quand c'est un format « meilleur/lequel choisir »

Si le titre prend la forme d'un classement ou d'une aide au choix (« Meilleur X »,
« X : lequel choisir ? », « X vs Y : lequel choisir ? »), ajoute l'année en
cours dans le titre (« Meilleur X en 2026 », « X en 2026 : lequel choisir ? »).
Beaucoup de monde tape l'année dans sa recherche pour un guide d'achat, et ça
signale la fraîcheur du contenu à Google. Ajoute aussi une variante datée dans
`keywords` (ex. `"meilleur X 2026"`) en plus des mots-clés existants — ne
remplace pas les mots-clés déjà présents, ajoute-la en plus.
Ne force pas l'année sur un titre qui n'est pas un format classement/choix.

## Format du frontmatter

```md
---
title: "Titre avec le mot-clé principal en tête"
seoTitle: "Balise title ≤ 60 caractères si le titre est plus long"
description: "Méta-description SEO, 120 à 155 caractères, mot-clé principal, envie de cliquer."
pubDate: AAAA-MM-JJ   # date du jour
author: "Rédaction"
keywords: ["mot-clé principal", "variante 1", "variante 2"]
category: "machines"   # UNIQUEMENT : machines | moulins | accessoires
# coverImage : NE PAS mettre d'URL. La couverture est téléchargée localement
# (public/covers/<slug>.jpg) exactement comme les images produits.
coverAlt: "Description factuelle de l'image"
draft: true            # le process local passe à false après avoir ajouté les images
products:
  - asin: "B0XXXXXXXX"        # UN SEUL produit — voir « RÈGLE CRITIQUE » plus bas
    title: "Marque Modèle — 2-3 caractéristiques clés"
    blurb: "Une phrase : pour qui / pourquoi ce produit."
sources:              # 2 à 4 sources fiables, ouvertes et vérifiées
  - label: "Organisme ou fabricant, « Titre de la page »"
    url: "https://..."
faq:
  - question: "Question fréquente réelle sur le sujet ?"
    answer: "Réponse honnête et concrète, 2-3 phrases."
---
```

## Structure du corps

- **800 mots minimum** de contenu utile.
- 4 à 6 titres `##` (h2), formulés naturellement et propres au sujet : jamais le même plan d'un article à l'autre. Exemples : « Réservoir, tasses par cycle, arrêt automatique » plutôt que « Les critères qui comptent », « Seul, en couple ou en famille » plutôt que « Comment choisir selon ton usage ». Fin variée (intertitre lié au sujet, checklist, paragraphe final sans intertitre), jamais de `## Conclusion`, `## En résumé`, `## Ce qu'il faut retenir` ou `## Notre avis` systématiques. Voir « Pas de moule répété » dans ROUTINE.md.
- Ponctuation : jamais de tiret long (—) ni de demi-cadratin (–) comme ponctuation ; virgule, deux-points ou parenthèses à la place.
- Ton : tutoiement, direct, honnête, sans jargon marketing. On assume les
  compromis. **Ne jamais inventer** de chiffres précis (prix, notes) invérifiables.
- Vocabulaire café à mobiliser selon le sujet : mouture, meules, pression (bars),
  crema, extraction, fraîcheur des grains, entretien/détartrage, pour-over, etc.

## RÈGLE CRITIQUE : le produit Amazon (ASIN)

**Chaque article doit contenir UN SEUL produit avec un vrai ASIN.** Une fois
l'ASIN présent, l'humain n'a plus qu'à déposer l'image
`public/products/<ASIN>.jpg`. Ne laisse donc PAS `products: []` — fais la
recherche. Mais n'invente JAMAIS un ASIN (lien cassé = zéro commission).
N'ajoute JAMAIS un deuxième produit — le format n'en veut qu'un (voir la
section format éditorial plus haut).

**Méthode quand `amazon.fr` est bloqué (routine cloud) :** WebSearch fait remonter
des URLs Amazon.
1. `WebSearch` : `<produit> amazon.fr` (ex. `moulin à café électrique amazon.fr`).
2. Repère les URLs `amazon.fr/.../dp/XXXXXXXXXX` — les 10 caractères après `/dp/`
   = l'ASIN (commence par `B0`).
3. Confirme avec `"<ASIN>" amazon` : la page doit bien correspondre au produit,
   sur le marché **français** (amazon.fr, pas .it/.com/.de — un même produit a
   un ASIN différent selon le pays).
4. Choisis le produit le plus représentatif du sujet — celui que tu
   recommanderais spontanément, pas forcément le moins cher ni le plus cher.

En dernier recours seulement : `products: []` + une ligne
`# TODO-HUMAIN: ASIN à vérifier sur amazon.fr — <marque modèle envisagé>`.

- **Un seul produit par article** — le bloc « Notre choix » en fin de page.
- **Ne remplis pas le champ `image:` du produit** : l'humain dépose
  `public/products/<ASIN>.jpg` et l'image apparaît automatiquement.
- **N'ajoute pas de bloc `comparison`.** Ce format a été abandonné (il
  comparait deux SKU précis, ce qui devenait faux dès que l'un des deux
  changeait de prix ou de stock). Compare des approches en prose dans
  une section sur les usages (intertitre propre au sujet) plutôt que deux produits nommés.

## Règle images (couverture + produits : tout est géré en local)

Ne cherche PAS d'URL d'image. Les photos sont téléchargées par le process local,
comme les images produits :

- **Couverture** : n'ajoute pas de `coverImage`. Renseigne seulement `coverAlt`
  et ajoute dans le frontmatter une indication pour le process local :
  `# COVER: <mots-clés en anglais pour trouver la photo>` (ex. `# COVER: pour over coffee dripper`).
  Le process local téléchargera la photo dans `public/covers/<slug>.jpg`, détectée
  automatiquement au build.
- **Produits** : ne remplis pas `image:`. Le process local dépose
  `public/products/<ASIN>.jpg`.

## Commit

Message clair (`Nouveaux brouillons : <titres>`) + push sur `main`.
Les articles restent `draft: true` (invisibles) jusqu'à ce que le process local
ajoute les images et passe `draft: false`.
