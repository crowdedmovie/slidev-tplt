# slidev-tplt

![Markdown](https://img.shields.io/badge/Markdown-222222) ![Vue](https://img.shields.io/badge/Vue-35495e) ![Node.js 24](https://img.shields.io/badge/Node.js-24-43853d)

Base réutilisable pour créer des présentations [Slidev](https://sli.dev/). Le fichier `slides.md` est l’entrée du diaporama. Il affiche le [catalogue d’exemples](catalogue.md) au départ et peut être remplacé pour chaque sujet.

## Démarrage

Utilise Node.js 24 et npm depuis la racine du clone.

```sh
npm ci
npm run dev
```

Ouvre l’adresse affichée dans le terminal. La vue d’ensemble est accessible avec **O** ou via `/overview/`. Pour les notes et le suivi des clics, ouvre `/presenter/`. La commande `npm run build` produit le site statique dans `dist/`.

## Nouvelle présentation

1. Cloner le dépôt et installer les dépendances avec `npm ci`.
2. Appeler [`$slidev-brief-research`](.agents/skills/slidev-brief-research/SKILL.md) avec le sujet, le public, la durée et les documents disponibles. Répondre aux questions de cadrage avant que l’agent lance la recherche et produise `presentation-brief.md`.
3. Appeler [`$slidev-plan-design`](.agents/skills/slidev-plan-design/SKILL.md) avec le brief pour préparer le déroulé, le rendu, les séquences de clics et les transitions dans `presentation-plan.md`.
4. Appeler [`$slidev-build-verify`](.agents/skills/slidev-build-verify/SKILL.md) avec le plan pour réaliser les slides, rédiger les notes d’oral et vérifier la compilation, le rendu et les interactions.

## Ouvrir la présentation

Pour remplacer le catalogue dans `slides.md`, retire `hide: true` et le bloc qui importe `src: ./catalogue.md`. Adapte `title` et `info` à ton sujet.

Dans le frontmatter de la première slide, utilise `layout: cover` et `class: deck-cover` pour afficher le fond opposé de la palette. La touche **D** conserve ce contraste avec la suite. Ajoute `hideInToc: true` pour exclure la couverture du sommaire. Un simple titre Markdown suffit. L’illustration du [catalogue](catalogue.md) est facultative.

Garde les mentions utiles au public et reporte les détails après le titre. La deuxième slide du catalogue combine une introduction courte et un sommaire cliquable. Pour un exposé en plusieurs parties, annonce les grandes étapes puis développe le contexte sur une slide distincte si nécessaire. Pour une intervention courte, on peut entrer directement dans le sujet.

## Palette de couleurs

Dans le premier bloc YAML de [slides.md](slides.md), remplace la valeur de `data-palette` en conservant `theme: default`. Si tu lances directement [catalogue.md](catalogue.md), modifie ce fichier à la place.

```yaml
htmlAttrs:
  data-palette: emerald
```

La palette sélectionnée à l’origine est **Catppuccin**. Chaque palette possède un mode clair et un mode sombre. Utilise la touche **D** ou le bouton soleil/lune dans Slidev pour basculer entre les deux.

| Palette | Valeur de `data-palette` | Mode clair | Mode sombre |
| --- | --- | --- | --- |
| Slidev | `default` | Blanc | Anthracite |
| Catppuccin | `catppuccin` | Latte | Mocha |
| Snow Country | `snow-country` | Gris perle | Gris graphite |
| Tottori Dunes | `tottori-dunes` | Crème et ocre | Bleu marine et sable |
| Low Tide | `low-tide` | Vert d’eau et pétrole | Bleu profond et vert d’eau |
| Cedar Smoke | `cedar-smoke` | Lin et brun | Brun et beige |
| Harbor Dawn | `harbor-dawn` | Rose pâle et vieux rose | Bleu nuit et rose poudré |
| Emerald | `emerald` | Blanc légèrement vert et émeraude | Vert profond et menthe |

Pour mettre à jour une ancienne présentation, remplace `nord` par `snow-country`, `gruvbox` par `cedar-smoke`, `rose-pine` par `harbor-dawn` et `solarized` par `low-tide` ou `tottori-dunes`. Les anciens identifiants ne sont plus pris en charge.

### Rôles des couleurs

Les huit palettes proposent les mêmes classes en clair et en sombre. La slide [« Quel atelier dédoubler ? »](catalogue.md#quel-atelier-dédoubler-) montre comment passer d’un tableau à une valeur clé puis à une décision. Choisis les rôles utiles au message.

| Classe | Usage |
| --- | --- |
| `deck-panel` | Fond neutre pour regrouper des éléments |
| `deck-tint` | Fond légèrement teinté pour isoler une information |
| `deck-accent-text`, `deck-secondary-text` | Valeur clé et repère secondaire |
| `deck-accent-block` | Aplat de la couleur principale avec texte assorti |
| `deck-contrast` | Fond opposé à la slide pour une conclusion ou une décision |
| `deck-success`, `deck-warning`, `deck-critical` | Texte de statut accompagné d’un libellé explicite |

Les couleurs de texte sont prévues pour le fond courant, neutre ou teinté. Sur les aplats d’accent et de contraste, garde la couleur de texte héritée. Pour un graphique personnalisé, utilise les variables CSS de [styles/index.css](styles/index.css), par exemple `var(--deck-accent)`. Certaines teintes ont été adaptées pour la lisibilité.

## Typographie

Le template utilise [Barlow](https://tribby.com/fonts/barlow/) pour les titres et [IBM Plex Sans](https://www.ibm.com/design/language/typography/typeface/) pour le texte et les chiffres. Conserve le bloc `fonts` en tête de `slides.md` lorsque tu remplaces les slides de démonstration. `fonts.sans` définit la police du texte et `fonts.custom` charge Barlow, appliquée aux titres dans `styles/index.css`. Slidev charge ces polices depuis Google Fonts.

## Catalogue de départ

Les 28 slides restent disponibles dans [`catalogue.md`](catalogue.md) après le remplacement de `slides.md`. Lance `npm run dev -- catalogue.md` depuis la racine pour les consulter. Le sommaire et la vue d’ensemble donnent accès aux exemples de révélations, transitions, annotations, objets déplaçables, diagrammes, code et autres fonctionnalités. Le style sert de point de départ.

Les [View Transitions](https://sli.dev/features/) dépendent du navigateur. [Monaco Runner](https://sli.dev/features/monaco-run) exécute JavaScript et TypeScript par défaut. Monaco et Mermaid peuvent générer des fichiers volumineux dans le build.

## Guider une démonstration

Les slides 3 à 5 illustrent une révélation, un remplacement et un déplacement avec une billetterie fictive. Les slides 7 et 8 conservent une même valeur pendant le changement de point de vue. La slide 14 utilise `$clicks` et les styles définis dans le diagramme Mermaid pour faire avancer le contour actif avec l’explication.

Pour les extraits courts, ajoute `class: deck-short-code` au frontmatter de la slide (17 px, interligne de 26 px). Les slides 18 et 19 montrent la surbrillance et Magic Move. Monaco utilise ses propres options. Reprends le bloc `editorOptions` et la référence `$frontmatter.editorOptions` de la slide 20.

La slide 21 utilise [CounterDemo](components/CounterDemo.vue). Déplace le curseur ou utilise ses flèches pour comparer le solde, la jauge et le statut avant, au niveau et après le seuil de 15 billets. Le modèle suppose un tarif unique et une seule charge fixe.

## Choisir une composition

Pars de ce que le public doit comprendre. Les exemples du [catalogue](catalogue.md) se combinent ou se simplifient selon le sujet.

| Besoin | Exemple | À adapter |
| --- | --- | --- |
| Expliquer un mécanisme | 22 · Lire le relief | Texte libre et illustration SVG dans `two-cols`. Rapprocher les légendes de ce qu’elles décrivent. |
| Justifier une décision | 23 · Quel atelier dédoubler ? | Tableau, valeur isolée et conclusion contrastée. |
| Donner une proportion | 24 · Le retour des lecteurs | Chiffre dominant et grille de points. Garder le pourcentage, le nombre de points pleins et le total cohérents. |
| Situer des jalons | 25 · Du manuscrit à la librairie | Frise ordonnée. Les intervalles sont réguliers ici. Préciser si l’espacement ne représente pas une durée. |
| Comparer des valeurs | 26 · Quel trajet gagne le plus de temps ? | [ComparisonBars](components/ComparisonBars.vue) prend des lignes `{ label, before, after }` avec des valeurs positives ou nulles et une unité commune. L’échelle part de zéro. |
| Montrer une transformation | 27 · Simplifier une consigne | Texte initial, explication puis résultat en deux clics. |

Les cartes conviennent pour des éléments indépendants qu’on veut parcourir séparément. Si tous les blocs se ressemblent, vérifier si leur position, l’espace ou un lien visuel suffisent à montrer leur relation.

## Icônes

Utilise les icônes avec parcimonie, par exemple pour distinguer deux catégories ou signaler un avertissement. Garde une seule famille pour les icônes comparables sur une même slide et un libellé visible si le sens est important. Évite les émojis sur les slides.

| Besoin | Source et intégration |
| --- | --- |
| Action, état ou concept courant | [Carbon](https://icon-sets.iconify.design/carbon/) par défaut, par exemple `<carbon-warning />`. |
| Concept ou objet mieux représenté | [Material Design Icons](https://icon-sets.iconify.design/mdi/) en complément de Carbon, par exemple `<mdi-account-circle />`. |
| Illustration ponctuelle d’une idée | [Unicons Monochrome](https://icon-sets.iconify.design/uim/), par exemple `<uim-rocket />`. |
| Produit, projet ou marque nommée | [SVG Logos](https://icon-sets.iconify.design/logos/), par exemple `<logos-vue />`. Si un fichier ou une variante officielle est requis, vérifie ses conditions d’usage et place le SVG officiel dans `public/images/`. |
| Symbole propre au sujet | Si les collections ne proposent rien d’assez clair, crée un SVG simple assorti aux autres icônes. Intègre-le dans la slide ou place-le dans `public/images/` s’il sert ailleurs. |

La slide [« Choisir une icône »](catalogue.md#choisir-une-icône) montre les quatre collections déjà installées et un SVG sur mesure. Les icônes redondantes avec un libellé portent `aria-hidden="true"`. Si un logo est affiché seul, donne-lui un nom accessible. Pour une autre collection, suis le [guide Slidev](https://sli.dev/features/icons) et ajoute son paquet Iconify si le besoin le justifie.

## Positionnement

En mode développement, double-cliquer un objet déplaçable pour le déplacer, le redimensionner ou le tourner. Les coordonnées sont stockées dans le frontmatter `dragPos` sous la forme `gauche,haut,largeur,hauteur,rotation`. Conserver ces valeurs et leurs identifiants lors des modifications sans rapport avec la position. Préférer le frontmatter aux coordonnées intégrées à la directive : [Slidev signale des limites de mise à jour de ces dernières](https://sli.dev/features/draggable.html). Garder les titres et paragraphes dans le flux normal ; encapsuler un diagramme complet dans un conteneur lorsque son déplacement global est utile.

Après un ajustement, recharge la page et vérifie le diff Git. Les nouvelles coordonnées sont écrites dans les sources. Pour un composant interactif, vérifie aussi que ses contrôles restent utilisables.

## Ajouter une image

Placer une capture, par exemple `capture.png`, dans `public/images/` puis la référencer dans une slide : `![Description](/images/capture.png)`. La slide 16 du [catalogue](catalogue.md) montre une image locale et sa légende dans un même conteneur `<v-drag>` : remplacer le chemin de l’image et adapter son texte alternatif. La position du groupe est enregistrée dans `dragPos`. Le collage direct du presse-papiers dans une slide n’a pas été vérifié ; l’ajout d’un fichier et de sa référence est le parcours documenté.

## Export PDF

Après `npm ci`, installe les outils d’export si nécessaire. L’option `--no-save` garde Playwright hors des dépendances du template. Une nouvelle installation avec `npm ci` retire ce paquet.

```sh
npm install --no-save playwright-chromium
npx playwright install chromium
```

Pour exporter `slides.md`, choisis la version adaptée au lecteur.

```sh
# État initial puis une page par clic
npm run export -- --with-clicks --output presentation-etapes.pdf

# Une page par slide, à la dernière étape
npm run export -- --output presentation.pdf
```

Pour essayer le catalogue indépendamment de ta présentation, lance `npm run export -- catalogue.md --with-clicks --output catalogue-etapes.pdf`. Le catalogue actuel donne 46 pages avec les étapes et 28 sans. Ajoute `--dark` pour la variante sombre.

Les étapes conservent les apparitions, remplacements et déplacements successifs. Les animations restent figées. Les manipulations libres du curseur Vue et de Monaco ne créent aucune page supplémentaire. Dans le PDF du catalogue, le sommaire est lisible, mais ses liens de navigation restent propres au diaporama web.

Vérifie le PDF lui-même, en particulier les changements de surbrillance, les schémas et les éléments déplaçables. Un export compact peut masquer une étape indispensable à la compréhension.

## Maintenance

Le [backlog](BACKLOG.md) regroupe les vérifications restantes et les idées à étudier. Consulte [AGENTS.md](AGENTS.md) pour les conventions de travail. Le dépôt est destiné à être cloné, sans publication de paquet ni déploiement automatique.
