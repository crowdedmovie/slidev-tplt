---
name: slidev-plan-design
description: "Concevoir le déroulé, la direction visuelle et les interactions d’une présentation Slidev à partir d’un brief."
disable-model-invocation: true
---

# Plan et direction visuelle d’une présentation Slidev

## 1. Reprendre le cadrage et étudier le catalogue

- Read `presentation-brief.md` or the equivalent user input. Even when invoked directly, ask for any missing audience, subject familiarity, objective, depth, pace, speaking time, Q&A and delivery decisions before planning. Reuse confirmed answers. Only make assumptions the user explicitly delegates.
- Respect the agreed source scope, including local-only restrictions. Consult existing Markdown research notes and return to the originals for precise evidence or missing context. Flag gaps that affect the plan.
- Avant de choisir les dispositions et les effets, parcours toutes les sections du [catalogue Slidev](../../../catalogue.md) pour inventorier les exemples disponibles. Sélectionne ceux qui servent le propos et le rythme, notamment parmi les dispositions, révélations, annotations, transitions, diagrammes, objets déplaçables et démonstrations de code. Tu peux simplifier ou combiner des exemples et concevoir une composition originale. Si tu reprends un mécanisme du catalogue, vérifie son code et indique dans le plan la référence utile à sa réalisation. Ouvre le catalogue si l’effet ou sa lisibilité mérite d’être vu.
- Choisis une palette parmi `default`, `catppuccin`, `snow-country`, `tottori-dunes`, `low-tide`, `cedar-smoke`, `harbor-dawn` et `emerald`. Consulte les [variantes claires et sombres](../../../README.md#palette-de-couleurs) selon le sujet et les conditions de diffusion. Inscris la valeur exacte de `htmlAttrs.data-palette` et le mode à vérifier dans le plan. Respecte le choix explicite de l’utilisateur.
- Consulte les [rôles des couleurs](../../../README.md#rôles-des-couleurs) et l’exemple « Quel atelier dédoubler ? ». Choisis ce qui mérite un accent selon le message (valeur, décision, état…). Garde le même sens pour une couleur au fil des slides. Une slide simple peut rester neutre. Réserve les couleurs de statut aux états réels et précise aussi leur sens par un libellé.
- Adapte la hiérarchie et les dispositions au sujet, au public et aux conditions de présentation. Dans le plan, prévois Barlow pour les titres et IBM Plex Sans pour le texte courant et les chiffres, sauf demande explicite de l’utilisateur.
- Pour les cartes et encadrés, prévois un fond uni ou une bordure neutre régulière. N’utilise aucun liseré, bande ou bordure d’accent décorative sur un seul côté, quelle que soit sa couleur.
- Prévois une icône quand elle aide à distinguer, repérer ou comprendre un élément. Cherche d’abord dans Carbon pour les actions, états et concepts courants. Choisis Material Design Icons si son symbole est plus clair, Unicons Monochrome pour une illustration ponctuelle, SVG Logos ou le SVG officiel pour une marque et un SVG sur mesure pour une idée sans équivalent clair. Indique le rôle et la source dans le plan. Garde une seule famille pour les icônes comparables sur une même slide et évite les émojis. Consulte les [conventions d’intégration](../../../README.md#icônes).

## 2. Concevoir la mise en scène et le rythme

Organise le déroulé autour du message à retenir. Choisis le nombre de slides et répartis le temps en comptant les étapes à l’écran, les démonstrations et les questions prévues. Conçois une [ouverture adaptée au public](../../../README.md#ouvrir-la-présentation). Sur la couverture contrastée, donne la priorité au titre. Garde uniquement les mentions utiles et confirmées (auteur, établissement, cursus…), un sous-titre bref ou un visuel si cela éclaire le sujet. Réserve les chiffres de cadrage, les détails et le déroulé pour la suite.

Choisis comment orienter le public selon la durée et la complexité. Regroupe le fil conducteur et le contexte quand ils tiennent en quelques lignes. Si le parcours mérite sa propre slide, annonce les grandes étapes puis présente le contexte séparément. Si la suite est évidente, entre directement dans le sujet. Le titre « Sommaire » et la liste exhaustive des slides sont facultatifs.

Pour chaque slide, consigne les éléments suivants.

- Le titre provisoire, le rôle dans le déroulé, le message principal, le temps prévu et les preuves ou exemples avec leurs sources.
- Ce qui doit attirer le regard en premier et comment le faire ressortir. Consulte les [exemples de composition](../../../README.md#choisir-une-composition). Choisis selon la relation à montrer. Associe par exemple un texte à une illustration pour expliquer un mécanisme, un chiffre à son dénominateur pour situer une proportion ou des barres alignées pour comparer des valeurs. Une frise peut relier des jalons et une révélation progressive montrer une transformation.
- Utilise des cartes pour regrouper des éléments indépendants ou isoler un complément utile à côté d’un tableau, d’un texte ou d’un graphique. Si toute la slide devient une grille de cartes, vérifie que la comparaison entre éléments de même rang le justifie. Garde du texte libre quand l’espace et la typographie suffisent. Répète une composition si cela facilite le suivi.
- Choose what the audience needs to see, what the speaker can explain and what belongs in an appendix. Select evidence for its contribution to the main point. Keep essential context in standalone PDFs. When several ideas each need explanation, consider separate slides or staged reveals within the time budget. Identify the composition and resources to reuse, create, obtain or verify.
- Ce qui est visible à l’arrivée. Pour une slide interactive, indique dans l’ordre l’action et le résultat de chaque clic, les effets qui se déclenchent ensemble et les éléments qui restent visibles ou disparaissent. Associe chaque effet à un moment de l’oral et nomme le mécanisme Slidev envisagé. Par exemple, le dernier élément d’une comparaison apparaît avec `v-click` et une annotation `v-mark` regroupe au même clic les éléments que le public vient de découvrir.
- La règle de transition entre les slides et les exceptions utiles. Définis une transition par défaut si elle suffit à la plupart des enchaînements.

Pour une [démonstration](../../../README.md#guider-une-démonstration), choisis une situation concrète. Fais suivre le même objet quand il se déplace ou change d’état. Dans un diagramme, associe chaque explication à l’étape visible. Pour une simulation, définis la question à tester, le paramètre, son domaine et les résultats liés. Si un seuil a un sens, prévois un libellé et un repère visuel pour le rendre perceptible.

Dose les interactions selon le public, le temps disponible et le rôle de la slide. Une slide statique convient si le public doit lire des données à son rythme. Pour un PDF, indique si le lecteur doit suivre les étapes ou voir uniquement le résultat. Prévois un état lisible sans manipulation pour les démonstrations interactives.

## 3. Livrer le plan

Écris `presentation-plan.md` à la racine du clone, sauf si l’utilisateur demande une autre destination ou une réponse dans le chat. Rassemble le déroulé numéroté, le budget de temps, la direction visuelle et les décisions ou ressources encore ouvertes. Vérifie que le total tient dans la durée, que les affirmations importantes renvoient à des sources et que les séquences d’affichage sont assez précises pour être implémentées.

Si seul le plan est demandé, remets-le pour relecture et arrête-toi sans modifier `slides.md`. Pour une demande de présentation complète, transmets-le à l’étape de réalisation. Attends l’accord de l’utilisateur s’il a demandé une revue intermédiaire.
