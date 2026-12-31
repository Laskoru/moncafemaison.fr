# Backlog de sujets d'articles

> **Rappel avant chaque article (voir CONTENT_PLAYBOOK.md)** : 1 article par semaine au
> maximum ; mettre à jour un article existant vaut mieux que publier un article moyen ;
> aucune expérience, aucun test ni chiffre inventé ; 2 à 4 sources fiables dans `sources` ;
> au moins 2 liens entrants depuis des articles existants, vérifiés par grep avant commit.

La routine prend la première idée non cochée, écrit l'article en brouillon,
puis coche l'idée. Ajoute librement de nouvelles idées en bas.
Format : `- [ ] Sujet : angle ; catégorie : <catégorie>`.

> **Consignes techniques pour la routine (22/10/2026, économie de tokens)**
> - Unsplash : appelle search_photos avec `per_page: 4` (les réponses à 8 photos sont très longues). Une seconde recherche seulement si aucune des 4 ne montre le sujet.
> - Légifrance, economie.gouv.fr (DGCCRF), EUR-Lex, dyson.fr, miele.fr et certains sites de fabricants renvoient 403 ou une page vide à WebFetch : un seul essai par URL, puis `curl -sL -A "Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/141.0" <url>` ; si ça échoue encore, prends une autre source (service-public.gouv.fr, notice PDF du fabricant) au lieu de réessayer.
> - Ne relis pas un fichier déjà lu et ne relance pas une recherche déjà faite.

## 🎯 En tête : dépannage « marque + panne » (01/12/2026)

Les pages qui tiennent après la mise à jour Google de novembre sont les pannes précises (Senseo qui clignote, Magnifica S, Nespresso qui clignote). Les guides d'achat génériques chutent : ils sont gelés plus bas. Sources : notice ou page d'aide officielle de la marque ; un seul symptôme par article ; lien vers la fiche /codes-erreur/ de quellegarantie.fr quand elle existe (sans recopier le tableau de codes).

- [x] De'Longhi Magnifica S : triangle rouge qui clignote, que faire : bac à marc, groupe infuseur, réservoir ; requête « delonghi magnifica s triangle rouge » ; catégorie : machines (conseil)
- [x] Nespresso qui clignote après un détartrage : sortir du mode détartrage ; requête « nespresso clignote après détartrage » ; catégorie : machines (conseil)
- [ ] Dolce Gusto qui ne coule plus et clignote rouge : causes et gestes ; requête « dolce gusto ne coule plus clignote rouge » ; catégorie : machines (conseil)
- [x] Senseo qui ne chauffe plus : ce qu'on vérifie soi-même avant le SAV ; requête « senseo ne chauffe plus » ; catégorie : machines (conseil)
- [x] Nespresso Vertuo qui ne reconnaît pas la capsule : code-barres, tête, nettoyage ; requête « vertuo ne reconnait pas la capsule » ; catégorie : machines (conseil)
- [x] De'Longhi : voyant détartrage qui reste allumé : réinitialiser l'alerte ; requête « voyant détartrage delonghi ne s'éteint pas » ; catégorie : machines (conseil)
- [ ] De'Longhi Magnifica S ne fait plus de mousse : nettoyer la buse et le cappuccinatore ; requête « magnifica s ne fait plus de mousse » ; catégorie : machines (conseil)
- [ ] Philips 2200 voyant qui clignote : signification des voyants ; requête « philips 2200 voyant clignote » ; catégorie : machines (conseil)
- [ ] Philips LatteGo ne mousse plus : nettoyage et montage ; requête « lattego ne mousse plus » ; catégorie : machines (conseil)
- [ ] Machine à grain Krups qui ne broie plus : grain, réglage, broyeur ; requête « krups ne broie plus » ; catégorie : machines (conseil)
- [ ] Broyeur De'Longhi qui fait un bruit anormal : corps étranger, réglage de mouture ; requête « delonghi bruit broyeur » ; catégorie : machines (conseil)
- [ ] Cafetière italienne qui ne monte pas : joint, mouture, tassage, feu ; requête « cafetière italienne ne monte pas » ; catégorie : preparer (conseil)
- [ ] Café filtre : combien de cuillères par tasse ; requête « café filtre dose » ; catégorie : preparer (conseil)
- [ ] Joint de groupe infuseur De'Longhi : quand et comment le changer ; requête « joint groupe infuseur delonghi » ; catégorie : accessoires

## Audit SEO : détartrage par marque et lait (31/12/2026)

Questions relevées dans les suggestions Google, absentes du site et de cette liste.

- [ ] Détartrer une Tassimo Bosch, avec ou sans disque de détartrage : le programme selon le modèle, ancien modèle sans disque, voyant qui reste allumé ; requêtes « détartrage tassimo », « détartrage tassimo bosch sans disque », « détartrage tassimo bosch ancien modèle » ; lier meilleur-detartrant-machine-a-cafe et /durete-eau-cafe/ ; slug : detartrage-tassimo-bosch ; catégorie : machines (notices Bosch)
- [ ] Détartrer une Dolce Gusto Krups, même sans bouton dédié : programme automatique ou manuel selon le modèle ; requêtes « détartrage dolce gusto krups sans bouton », « détartrage dolce gusto automatique » ; lier dolce-gusto-ne-coule-plus-clignote-rouge et /durete-eau-cafe/ ; slug : detartrage-dolce-gusto-krups ; catégorie : machines (notices Krups et Nescafé Dolce Gusto)
- [ ] Faire une mousse de lait sans mousseur : bocal secoué, fouet, piston de French press, et les limites de chaque méthode ; requêtes « mousse de lait sans mousseur », « faire mousse de lait sans mousseur » ; lier meilleur-mousseur-lait ; slug : mousse-de-lait-sans-mousseur ; catégorie : preparer (sans produit)
- [ ] Quel lait végétal mousse le mieux pour un cappuccino : avoine, soja, amande, versions barista, température ; requêtes « lait végétal qui mousse le mieux », « faire mousser lait avoine », « faire mousser lait d'amande » ; lier meilleur-mousseur-lait ; slug : lait-vegetal-qui-mousse-le-mieux ; catégorie : preparer (sans produit)

## Requêtes Google peu couvertes (21/10)


## Requêtes Google peu couvertes (15/10)

Requêtes tirées des suggestions Google du 15/10/2026, absentes des articles publiés et du backlog, avec une page 1 Google faible ou moyenne (forums, pages étrangères ou génériques). Garde la requête principale dans le titre, la description et un titre ##.


## 🔎 Priorité SEO (Search Console du 14/10/2026)

- [x] Café filtre pas assez fort : 6 réglages à vérifier : dose, mouture, eau, température, filtre, entretien ; requêtes « café pas fort », « café trop dilué » ; liens vers le calculateur de dosage et le V60 ; catégorie : preparer (conseil, sans produit)
- [x] Ristretto : combien de café et d'eau, et comment le faire : ratio 1:1 à 1:1,5 au poids, quantité en tasse, réglage de la mouture ; requête « quantité d'eau pour un ristretto » ; catégorie : preparer (technique, sans produit)

## 🎁 Saison, priorité : à publier avant mi-octobre (indexés pour Noël / Black Friday)

## 🎯 Priorité : questions souvent cherchées et peu couvertes (recherche de mots-clés du 26/09/2026)

Requêtes réelles tirées des suggestions Google, avec peu de pages qui y répondent vraiment. Vérifié le 26/09/2026 : aucun article publié ne les traite déjà. Garde la requête principale dans le titre, la description et un titre ##.


## Machines & cafetières

- [x] V60 / pour-over : le kit pour débuter : le café filtre aromatique ; catégorie : machines

## Moulins à café


## Accessoires & entretien

- [x] Boîte à café hermétique : garder les grains frais plus longtemps ; catégorie : accessoires
- [x] Pichet à lait (pitcher) pour latte art ; catégorie : accessoires
- [-] Tasses et verres à café : le bon format selon la boisson ; catégorie : accessoires
 <!-- gelé 01/12 : guide d’achat générique, priorité au dépannage -->
- [-] Kit de nettoyage machine espresso : pastilles, brosses, chiffons ; catégorie : accessoires
 <!-- gelé 01/12 : guide d’achat générique, priorité au dépannage -->
- [-] Adoucisseur / filtre à eau pour cafetière : l'eau, clé du goût ; catégorie : accessoires
 <!-- gelé 01/12 : guide d’achat générique, priorité au dépannage -->
- [-] Thermomètre / accessoires latte art pour débuter ; catégorie : accessoires
 <!-- gelé 01/12 : guide d’achat générique, priorité au dépannage -->

## Ajouts (réserve)

- [-] Cafetière cold brew : le café infusé à froid ; catégorie : machines
 <!-- gelé 01/12 : guide d’achat générique, priorité au dépannage -->
- [-] Cafetière turque (ibrik) : le café à l'orientale ; catégorie : machines
 <!-- gelé 01/12 : guide d’achat générique, priorité au dépannage -->
- [-] Machine à café encastrable : pour cuisine équipée ; catégorie : machines
 <!-- gelé 01/12 : guide d’achat générique, priorité au dépannage -->
- [-] Cafetière à capsules rechargeables : réduire les déchets ; catégorie : machines
 <!-- gelé 01/12 : guide d’achat générique, priorité au dépannage -->
- [-] Percolateur à café pour recevoir (grandes quantités) ; catégorie : machines
 <!-- gelé 01/12 : guide d’achat générique, priorité au dépannage -->
- [-] Moulin à café pour French press : la mouture grossière idéale ; catégorie : moulins
 <!-- gelé 01/12 : guide d’achat générique, priorité au dépannage -->
- [-] Moulin à café silencieux : moudre sans réveiller la maison ; catégorie : moulins
 <!-- gelé 01/12 : guide d’achat générique, priorité au dépannage -->
- [-] Entretenir et nettoyer son moulin à café ; catégorie : moulins
 <!-- gelé 01/12 : guide d’achat générique, priorité au dépannage -->
- [-] Bouilloire électrique à température réglable ; catégorie : accessoires
 <!-- gelé 01/12 : guide d’achat générique, priorité au dépannage -->
- [-] Mug isotherme à café : garder son café chaud ; catégorie : accessoires
 <!-- gelé 01/12 : guide d’achat générique, priorité au dépannage -->
- [-] Distributeur de mouture (WDT) pour espresso ; catégorie : accessoires
 <!-- gelé 01/12 : guide d’achat générique, priorité au dépannage -->
- [-] Tapis de tassage (tamping mat) pour espresso ; catégorie : accessoires
 <!-- gelé 01/12 : guide d’achat générique, priorité au dépannage -->
- [-] Filtre à eau / carafe filtrante pour le café ; catégorie : accessoires
 <!-- gelé 01/12 : guide d’achat générique, priorité au dépannage -->
- [-] Conservation des grains : boîte hermétique sous vide ; catégorie : accessoires
 <!-- gelé 01/12 : guide d’achat générique, priorité au dépannage -->
- [-] Kit latte art pour débuter ; catégorie : accessoires
 <!-- gelé 01/12 : guide d’achat générique, priorité au dépannage -->
- [-] Tasses et mugs à espresso : quel format choisir ; catégorie : accessoires
 <!-- gelé 01/12 : guide d’achat générique, priorité au dépannage -->

## 🔎 Longue traîne (audit SEO du 22/09/2026)

- [ ] Quelle eau utiliser pour un bon espresso à la maison : dureté, filtration, calcaire : l'eau change le goût ; catégorie : preparer
- [ ] Porte-filtre pressurisé ou non pressurisé : quelle différence pour l'espresso : comprendre son panier et progresser ; catégorie : machines
- [ ] Quel café en grains choisir selon sa méthode (moka, piston, filtre) : torréfaction et mouture par méthode ; catégorie : preparer
- [ ] Comment nettoyer une cafetière à piston sans détartrant chimique : entretien naturel, bicarbonate et vinaigre ; catégorie : accessoires
