---
name: slidev-build-verify
description: "Implémenter un plan Slidev, rédiger les notes d’oral et vérifier la compilation, le rendu et les interactions."
disable-model-invocation: true
---

# Réalisation et vérification d’une présentation Slidev

## Implémenter le plan

Lis `presentation-plan.md` ou son équivalent, ainsi que `presentation-brief.md` s’il existe. Vérifie le sujet et applique l’ordre, le contenu, les choix visuels, les séquences de clics et les transitions du plan. Si l’utilisateur a demandé une validation intermédiaire, attends son accord avant de construire.

Follow the confirmed source restrictions throughout, including local-only requirements. Use the Markdown research notes when available and consult originals for verification or context. Keep the approved depth while trimming incidental details from the screen.

Travaille dans [`slides.md`](../../../slides.md) ou dans l’entrée indiquée par l’utilisateur. Consulte le code des exemples prévus dans le [catalogue](../../../catalogue.md) et les conventions du [README](../../../README.md). Préserve les identifiants et valeurs `dragPos` existants quand la position de l’élément reste hors du changement demandé.

Applique la valeur `htmlAttrs.data-palette` du plan dans le frontmatter du fichier d’entrée et contrôle le rendu dans les modes prévus. Si la palette manque dans un plan fourni, consulte la liste des [palettes disponibles](../../../README.md#palette-de-couleurs) et parcours le catalogue avant de compléter les choix techniques.

Pour une [couverture contrastée](../../../README.md#ouvrir-la-présentation), utilise `layout: cover` et `class: deck-cover` comme dans le catalogue. Le titre doit fonctionner seul. Adapte les mentions et l’éventuel visuel au sujet, sans reprendre les raccourcis du catalogue ni inventer d’identité. Suis le plan pour introduire le parcours et le contexte après la couverture.

Ajuste les détails de réalisation pour la lisibilité et la fiabilité. Si une limite technique impose un écart sur un effet prévu ou sur le déroulé, explique l’impact et soumets une solution de remplacement si elle change sensiblement l’oral ou le rendu. Signale toute donnée manquante dont dépend la présentation.

Utilise les [classes de couleur du template](../../../README.md#rôles-des-couleurs) comme dans « Quel atelier dédoubler ? ». Choisis selon le plan entre `deck-panel`, `deck-tint` et `deck-contrast`. Garde le texte hérité sur les fonds forts. Pour les valeurs et les états, préfère les rôles de la palette aux couleurs fixes. Vérifie dans les modes prévus que les accents se distinguent, que les libellés restent lisibles et que les états se comprennent sans couleur.

Respecte la hiérarchie visuelle du plan. Adapte ou combine les [exemples de composition](../../../README.md#choisir-une-composition) ou crée une disposition propre au sujet. Adapte les données, légendes, unités et étapes ensemble. Pour une comparaison avant/après de valeurs non négatives dans la même unité, le composant `ComparisonBars` fournit une échelle commune. Vérifie les proportions, l’ordre des jalons et la correspondance entre valeurs affichées et dessin. Un élément de texte peut rester directement sur le fond.

Pour les cartes et encadrés, utilise un fond uni ou une bordure neutre régulière. N’ajoute ni liseré, ni bande, ni bordure d’accent décorative sur un seul côté, quelle que soit sa couleur ou sa technique de réalisation.

Applique les [conventions d’intégration des icônes](../../../README.md#icônes) et reprends les exemples de la slide « Choisir une icône ». Privilégie Carbon si le plan ne précise pas la famille. Vérifie l’identifiant avant d’utiliser le composant `<collection-nom />`. Pour les icônes comparables sur une même slide, conserve la même famille et des tailles et couleurs cohérentes. Vérifie dans Playwright qu’elles apparaissent et restent lisibles dans les modes prévus.

Conserve le bloc `fonts` du frontmatter quand tu remplaces les slides de démonstration. Les titres utilisent Barlow via la feuille de style du template. Le texte courant et les chiffres utilisent IBM Plex Sans via `fonts.sans`, sauf choix différent demandé par l’utilisateur. Lors du contrôle dans Playwright, vérifie que les polices prévues ont effectivement chargé.

Pour les [démonstrations](../../../README.md#guider-une-démonstration), agrandis les extraits courts avec `deck-short-code` ou les options propres à Monaco. Vérifie que les lignes restent entières en projection. Contrôle les étapes du diagramme en avançant et en reculant. Dans une simulation, dérive les résultats du même état Vue et teste les bornes, les valeurs autour du seuil et les interactions à la souris et au clavier.

## Écrire les notes d’oral

Ajoute les notes à la fin de chaque slide, dans un commentaire HTML avant le séparateur suivant. Écris des repères de prise de parole en fragments courts et reliés. Garde l’idée à transmettre, les chiffres utiles, les nuances et le lien avec la suite. Chaque ligne doit permettre à l’orateur de reformuler naturellement. Évite les phrases prêtes à lire et les mots-clés isolés. Utilise des flèches ou des symboles pour rendre les liens explicites et place les repères de temps et de clic là où ils servent.

```html
<!--
- Seuil : 80 → 60
- Moins de cas manqués → plus de vérifications manuelles
- [click] Cas limite → transition vers les résultats
-->
```

## Vérifier et livrer

1. Exécute `npm ci` si les dépendances manquent, puis `npm run build`. Corrige les erreurs liées à la présentation.
2. Lance Slidev avec `npm run dev` et ouvre l’adresse locale affichée avec `playwright-cli open <url>` ou avec le Playwright configuré dans l’environnement. Attends le chargement des visuels et des polices. Utilise un viewport représentatif de la projection ou de la diffusion.
3. Parcours et inspecte chaque slide. Compare le rendu au plan, y compris les thèmes ou modes de rendu prévus. Cherche les textes coupés, les chevauchements, les éléments hors cadre, les visuels manquants et les problèmes de lisibilité. Vérifie l’absence de liseré décoratif sur les cartes et encadrés. Contrôle la console. En vue présentateur, vérifie que les notes se parcourent d’un coup d’œil et permettent de reformuler sans lire un texte préparé.
   Compare aussi les premières slides en vue d’ensemble. Vérifie que le titre domine, que la couverture se distingue de la suite et que le parcours reste clair. Parcours ensuite l’ensemble des miniatures. Repère les suites de grilles de cartes où le message se perd et simplifie les encadrements superflus. Vérifie à taille réduite que le regard va vers l’élément prévu au plan.
   Review each slide at the agreed pace, including the final state after all reveals. Can the audience identify the main point while listening? Can standalone readers follow it without narration? Remove redundant detail, shorten wording or move supporting points to concise speaker cues or an appendix. Preserve necessary evidence and qualifications. Never shrink text to squeeze in more content.
4. Pour les slides interactives, vérifie l’état initial, l’ordre des clics, les effets simultanés, le placement des annotations et le retour en arrière selon le plan. Vérifie les transitions et autres interactions prévues, dont la persistance du placement après rechargement quand un objet doit pouvoir être ajusté.
5. Si un PDF est prévu, suis le [guide d’export](../../../README.md#export-pdf). Utilise `--with-clicks` pour conserver les étapes, sauf si une version compacte est demandée. Inspecte les pages exportées. Compare leur nombre et leur ordre aux états prévus, puis vérifie notamment les diagrammes, le code et les objets positionnés.
6. Corrige les problèmes observés et vérifie à nouveau les éléments touchés. Remets la présentation avec un bilan distinct de la compilation, du rendu, des interactions et des exports réalisés, et indique les écarts au plan. Si l’environnement bloque un contrôle, précise le blocage et ce qui reste à vérifier.
