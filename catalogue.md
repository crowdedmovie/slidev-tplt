---
theme: default
fonts:
  sans: IBM Plex Sans
  custom: Barlow
  weights: '400,500,600,700'
htmlAttrs:
  data-palette: catppuccin
title: Catalogue Slidev
info: Exemples réutilisables pour créer une présentation.
transition: fade
layout: cover
class: deck-cover
hideInToc: true
drawings:
  persist: true
---

<div class="flex items-center justify-between gap-10">
<div>

# Catalogue Slidev

Animations, diagrammes et code interactif

</div>
<svg aria-hidden="true" viewBox="0 0 300 260" class="w-80 shrink-0" fill="none" stroke="currentColor" stroke-width="3" stroke-linejoin="round">
  <g transform="rotate(-12 150 130)">
    <path d="M22 84v117q0 10 10 10h206" opacity=".3" />
    <path d="M40 65v117q0 10 10 10h206" opacity=".6" />
    <rect x="58" y="46" width="216" height="127" rx="10" />
    <path d="M148 86l43 24-43 24z" fill="currentColor" />
  </g>
</svg>
</div>

<!--
- Un besoin de présentation → un exemple à adapter
- Passage au sommaire → choisir une démonstration
-->

---
layout: default
hideInToc: true
---

# Explorer le catalogue

<div class="mb-6">Explorez les exemples de mise en page, d’animation et de code. Les sources sont dans <code>catalogue.md</code>.</div>

<Toc columns="3" start="3" class="text-sm" />

<div class="mt-6 text-sm opacity-80">← → Étape précédente ou suivante · O Vue d’ensemble · D Mode clair ou sombre</div>

<!--
- Parcours libre → liens directs vers les exemples
- Démonstration pas à pas → flèches du clavier
-->

---
layout: default
---

# Révéler progressivement

Combien de billets faut-il vendre pour couvrir les frais du concert ?

<div class="mt-10 text-2xl leading-loose">
<v-clicks>

- Location de la salle · **180 €**
- Prix du billet · **12 €**
- Seuil de rentabilité · 180 ÷ 12 = **15 billets**

</v-clicks>
</div>

<div v-after class="mt-8 deck-accent-text text-2xl font-semibold">Dès le 16ᵉ billet, la soirée dégage un bénéfice.</div>

<!--
- Hypothèse → location comme seul coût
- [click] Frais fixes → [click] recette par billet
- [click] Équilibre à 15 → premier bénéfice à 16
-->

---
layout: default
---

# Faire apparaître et remplacer

Comment évolue la disponibilité de la dernière place ?

<div class="mt-14 text-center">
  <div class="text-xl">Concert du vendredi · 20 h</div>
  <div class="my-6 text-5xl font-bold">
    <v-switch>
      <template #0>1 place disponible</template>
      <template #1><span class="deck-warning">Place réservée</span></template>
      <template #2><span class="deck-warning">Paiement en cours</span></template>
      <template #3><span class="deck-accent-text">Concert complet</span></template>
    </v-switch>
  </div>
  <div v-click="[1, 3]" class="text-xl">Vente suspendue le temps de valider la commande.</div>
</div>

<!--
- Dernière place → un seul acheteur à la fois
- [click] Réservation temporaire → [click] paiement
- [click] Achat confirmé → disparition du message d’attente
-->

---
layout: default
clicks: 2
---

# Déplacer pour expliquer

Suivez le billet depuis la commande jusqu’à l’entrée en salle.

<div class="mx-auto mt-24 w-[810px]">
  <div class="grid grid-cols-3 text-center text-xl font-semibold">
    <span>Billetterie</span><span>Boîte de réception</span><span>Contrôle à l’entrée</span>
  </div>
  <div class="mx-auto my-6 flex w-[540px] items-center justify-between deck-accent-text">
    <span class="h-3 w-3 rounded-full bg-current" /><span class="h-0.5 flex-1 bg-current" />
    <span class="h-3 w-3 rounded-full bg-current" /><span class="h-0.5 flex-1 bg-current" />
    <span class="h-3 w-3 rounded-full bg-current" />
  </div>
  <div v-motion :initial="{ x: 0 }" :click-1="{ x: 270 }" :click-2="{ x: 540 }" class="ml-[55px] w-[160px] flex items-center justify-center gap-3 rounded deck-accent-block py-4 font-semibold">
    <carbon-ticket class="text-2xl" aria-hidden="true" /> Billet A12
  </div>
</div>

<!--
- Billet unique → suivre son identifiant
- [click] Envoi par courriel → [click] scan à l’entrée
-->

---
layout: default
transition: slide-left
---

# Transitions entre slides

Cette slide utilise `slide-left` pour rejoindre la suivante.

Les transitions peuvent être définies globalement ou par slide.

---
layout: default
transition: view-transition
---

# View Transition · avant

Quel soir affiche la plus forte demande ?

<div class="mt-20 grid grid-cols-3 items-center text-center text-xl">
  <div>Jeudi<div class="mt-4 text-4xl">42 places</div></div>
  <div>Vendredi<div style="view-transition-name: catalogue-card" class="mx-auto mt-4 w-52 rounded-lg deck-accent-block p-4 text-4xl font-bold">96 places</div></div>
  <div>Samedi<div class="mt-4 text-4xl">68 places</div></div>
</div>

<!--
- Comparaison des réservations fictives → pic du vendredi
- Slide suivante → garder le regard sur les 96 places
-->

---
layout: default
---

# View Transition · après

Vendredi · 100 places en salle

<div class="mt-16 flex items-center gap-12">
  <div style="view-transition-name: catalogue-card" class="rounded-xl deck-accent-block px-8 py-12 text-5xl font-bold">96 places</div>
  <div class="text-3xl leading-relaxed">Il reste <strong class="deck-accent-text">4 billets</strong><br>à vendre pour vendredi.</div>
</div>

<div class="mt-14 text-base">Les deux slides partagent le même <code>view-transition-name</code>. Effet expérimental selon le navigateur.</div>

<!--
- Même chiffre → changement de perspective
- Capacité moins réservations → quatre billets disponibles
-->

---
layout: default
dragPos:
  caption: 65,376,707,75
  badge: 517,163,307,118
---

# Déplacer une carte

Double-cliquez un objet pour le sélectionner, puis déplacez-le ou redimensionnez-le.

<div v-drag="'badge'" class="rounded deck-panel p-4">Directive v-drag</div>

<v-drag pos="caption">
  <div class="rounded-xl deck-accent-block p-5 shadow-lg text-center">Conteneur déplaçable</div>
</v-drag>

---
layout: default
dragPos:
  flow: 133,175,640,126
---

# Déplacer une architecture

Le diagramme entier est un seul objet. Double-cliquez pour l’ajuster.

<v-drag pos="flow">

```mermaid
flowchart LR
  Idea[Idée] --> Plan[Plan] --> Slides[Slides] --> Review[Relecture]
```

</v-drag>

---
layout: default
dragPos:
  connection: 302,175,330,-3
---

# Flèches et connexions

<div class="mt-20 flex justify-around text-xl"><span>Source</span><span>Destination</span></div>

<Arrow x1="220" y1="275" x2="570" y2="275" color="#0284c7" />
<v-drag-arrow pos="connection" color="#f97316" />

<p class="mt-24 opacity-70">Bleu : flèche fixe · orange : double-cliquez pour ajuster la connexion.</p>

---
layout: default
---

# Annotations automatiques

<div class="mt-24 text-center text-3xl leading-loose">
  Les réservations ferment <span v-mark.underline.orange="1">vendredi à 18 h</span>.<br>
  Il reste <span v-mark.circle.blue="2">4 places</span> pour le concert.
</div>

<div class="mt-16 text-center text-base">Avancez pour souligner l’échéance puis entourer la quantité.</div>

<!--
- [click] Quand agir → [click] combien de places
-->

---
layout: default
---

# Dessiner en direct

Utilisez les outils de dessin dans la barre de navigation pour annoter ce schéma.

<div class="mt-16 flex justify-around text-xl"><div class="border rounded p-5">Question</div><div class="border rounded p-5">Réponse</div></div>

<!--
Tester les outils de dessin en mode présentation et leur persistance, puis effacer les annotations de démonstration si nécessaire.
-->

---
layout: default
nodeStyles: |
  .node rect { stroke: var(--deck-accent); }
  .order rect { stroke-width: var(--order); }
  .pay rect { stroke-width: var(--pay); }
  .send rect { stroke-width: var(--send); }
---

# Expliquer un diagramme progressivement

Que devient une commande de billet ?

<div class="mt-14 flex justify-center" :style="{ '--order': $clicks === 1 ? '4px' : '1px', '--pay': $clicks === 2 ? '4px' : '1px', '--send': $clicks === 3 ? '4px' : '1px' }">

```mermaid {scale: 1.3, themeCSS: $frontmatter.nodeStyles}
flowchart LR
  A[Réservation]:::order --> B[Paiement]:::pay --> C[Envoi du billet]:::send
```

</div>

<div class="mt-14 text-center text-2xl">
  <v-switch>
    <template #1>La billetterie bloque la place choisie.</template>
    <template #2>La banque confirme le paiement.</template>
    <template #3>Le spectateur reçoit son billet par courriel.</template>
  </v-switch>
</div>

<!--
- Vue complète → suivre une seule commande
- [click] Place bloquée → [click] paiement validé → [click] billet envoyé
-->

---
layout: default
---

# Choisir une icône

<div class="mt-8 grid grid-cols-[2.5rem_18rem_1fr] items-center gap-x-5 gap-y-4 text-lg">
  <carbon-warning class="mx-auto text-3xl" aria-hidden="true" />
  <div class="font-semibold">Carbon</div>
  <div>Actions, états et concepts courants</div>
  <mdi-account-circle class="mx-auto text-3xl" aria-hidden="true" />
  <div class="font-semibold">Material Design Icons</div>
  <div>Complément si le symbole est plus clair</div>
  <uim-rocket class="mx-auto text-3xl" aria-hidden="true" />
  <div class="font-semibold">Unicons Monochrome</div>
  <div>Illustration ponctuelle d’une idée</div>
  <logos-vue class="mx-auto text-3xl" aria-hidden="true" />
  <div class="font-semibold">SVG Logos</div>
  <div>Identification d’une technologie, ici Vue</div>
  <svg class="mx-auto h-8 w-8" viewBox="0 0 32 32" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
    <path d="M16 8v8m0 0H7v8m9-8h9v8" />
    <circle cx="16" cy="5" r="3" />
    <path d="M4 24h6v5H4zm18 0h6v5h-6z" />
  </svg>
  <div class="font-semibold">SVG sur mesure</div>
  <div>Symbole propre au sujet, ici un flux qui se divise</div>
</div>

<!--
- Démo des familles → en pratique, une seule famille pour une série comparable
- Logo → SVG officiel si une variante précise est requise
-->

---
layout: default
dragPos:
  screenshot: 486,116,446,304
---

# Image et légende déplaçables

Double-cliquez la capture, puis déplacez ou redimensionnez le bloc.

<v-drag pos="screenshot">
  <figure class="m-0 rounded deck-panel p-3 shadow">
    <img src="/images/exemple-capture.svg" alt="Capture fictive d’un tableau de bord" class="w-full" />
    <figcaption class="text-sm mt-2">Exemple local · remplacez le fichier par votre capture</figcaption>
  </figure>
</v-drag>

---
layout: default
---

# Tableau et formule

| Étape | Durée | Objectif |
| --- | ---: | --- |
| Explorer | 10 min | Comprendre |
| Construire | 20 min | Expérimenter |
| Relire | 5 min | Améliorer |

<div class="mt-10 flex items-center justify-between gap-6">
<div class="text-2xl">

$T = \sum_{i=1}^{3} t_i = 10 + 20 + 5$

</div>
<div class="deck-tint rounded-lg px-8 py-4 text-xl">Durée totale <strong class="ml-4 deck-accent-text text-4xl">35 min</strong></div>
</div>

<!--
- Trois étapes successives → somme des durées
- Total hors pauses → 35 minutes
-->

---
layout: default
class: deck-short-code
---

# Lire du code progressivement

Trois catégories de billets, une seule recette à calculer.

```ts {1|2-3|4}
const sales = [60, 36, 24]
const revenue = sales.reduce((sum, amount) =>
  sum + amount, 0)
console.log(revenue)
```

<div v-click="2" class="mt-8 text-2xl">Recette totale <strong class="ml-4 deck-accent-text">120 €</strong></div>

<!--
- Montants par catégorie → euros
- [click] Addition avec une valeur initiale de zéro
- [click] Résultat → 120 €
-->

---
layout: default
class: deck-short-code
---

# Faire évoluer du code

Même calcul, deux écritures. Suivez la transformation de la boucle.

````md magic-move
```js
const sales = [60, 36, 24]
let revenue = 0
for (const amount of sales) {
  revenue += amount
}
console.log(revenue)
```
```js
const sales = [60, 36, 24]
const revenue = sales.reduce((sum, amount) => sum + amount, 0)
console.log(revenue)
```
````

<!--
- Boucle → accumulation explicite
- [click] reduce → même point de départ, même résultat
-->

---
layout: default
class: deck-short-code
editorOptions:
  fontSize: 17
  lineHeight: 26
---

# Modifier et exécuter

Combien reste-t-il après la location de la salle ?

```ts {monaco-run} {autorun: false, editorOptions: $frontmatter.editorOptions}
const price = 12
const tickets = 15
const rent = 180
console.log(price * tickets - rent)
```

Lancez le calcul avec le bouton de lecture, puis passez de 15 à 16 billets et relancez-le.

<!--
- 15 billets → équilibre
- Modifier tickets → 16 billets → 12 € de bénéfice
-->

---
layout: default
dragPos:
  interactive: 80,180,500,240,0
---

# Manipuler un paramètre

Faites varier les ventes et observez le solde de part et d’autre du seuil de rentabilité.

<v-drag pos="interactive">
  <CounterDemo />
</v-drag>

<!--
- Prix fixe · 12 € par billet → location à 180 €
- Curseur → comparer 14, 15 et 16 ventes
- Jauge et solde → même seuil, deux lectures
-->

---
layout: two-cols
layoutClass: items-center gap-10
---

# Lire le relief

<div class="mt-8 text-2xl leading-relaxed">
Une courbe de niveau relie les points de même altitude.
</div>

<div class="mt-6 text-xl leading-relaxed">
À gauche du sommet, les courbes se resserrent. On monte de 100 mètres sur une distance plus courte.
</div>

<div class="deck-accent-text mt-6 text-xl font-semibold">La pente y est plus forte.</div>

::right::

<svg viewBox="0 0 420 340" role="img" aria-label="Colline vue du dessus. Les courbes de 100, 200 et 300 mètres sont plus rapprochées à gauche." class="w-full">
  <g stroke="var(--deck-accent)" stroke-width="2" fill="var(--deck-accent)" fill-opacity=".09">
    <path d="M22 170C22 67 92 16 172 32S264 92 340 103S422 258 319 289S199 274 113 296S22 227 22 170Z" />
    <path d="M44 170C44 93 98 52 162 65S228 115 289 128S341 237 273 252S199 234 125 259S44 208 44 170Z" />
    <path d="M66 170C66 118 103 89 148 101S185 134 222 153S246 222 195 213S155 220 119 224S66 202 66 170Z" />
  </g>
  <path d="M113 172l10-17 10 17Z" fill="currentColor" />
  <g fill="currentColor" font-weight="600">
    <text style="font-size: 16px" x="146" y="179">300 m</text>
    <text style="font-size: 16px" x="250" y="187">200 m</text>
    <text style="font-size: 16px" x="336" y="195">100 m</text>
  </g>
</svg>

<!--
- Même dénivelé entre deux courbes → comparer les espacements
- Sommet → côté gauche plus raide, côté droit plus doux
-->

---
layout: default
---

# Quel atelier dédoubler ?

<div class="deck-secondary-text font-medium">Inscriptions fictives · 30 places par atelier</div>

<div class="mt-10 grid grid-cols-[2fr_1fr] items-stretch gap-10">
<table class="tabular-nums">
  <thead><tr class="deck-panel"><th>Atelier</th><th>Demandes</th><th>Capacité</th></tr></thead>
  <tbody>
    <tr><td>Gravure</td><td>21</td><td class="deck-success font-semibold">9 places libres</td></tr>
    <tr><td>Photo</td><td>30</td><td class="deck-warning font-semibold">Complet</td></tr>
    <tr><td>Céramique</td><td>48</td><td class="deck-critical font-semibold">Liste d’attente</td></tr>
  </tbody>
</table>
<div class="deck-tint rounded-lg flex flex-col justify-center px-7">
  <strong class="deck-accent-text text-7xl leading-none">18</strong>
  <div class="mt-2 text-xl">personnes en attente<br>en céramique</div>
</div>
</div>

<div class="deck-contrast mt-9 flex items-center gap-4 rounded-lg px-6 py-5 text-xl font-semibold">
  <carbon-calendar class="text-2xl" aria-hidden="true" />
  Ouvrir une deuxième session de céramique.
</div>

<!--
- Même capacité → trois situations distinctes, lisibles aussi sans couleur
- Céramique · 48 demandes − 30 places → 18 en attente
- Une session supplémentaire → toute la demande couverte
-->

---
layout: default
---

# Le retour des lecteurs

<div class="mt-12 grid grid-cols-2 items-center gap-12">
  <div>
    <strong class="deck-accent-text text-[7rem] leading-none tracking-tight">75 %</strong>
    <div class="mt-5 text-3xl leading-tight">des lecteurs sont revenus dans le mois.</div>
  </div>
  <figure class="m-0">
    <div class="grid grid-cols-8 gap-3" aria-hidden="true">
      <span v-for="i in 40" :key="i" class="aspect-square rounded-full border-2 border-current deck-accent-text" :class="{ 'bg-current': i <= 30 }" />
    </div>
    <figcaption class="mt-4 text-base">30 retours sur 40 premières visites</figcaption>
  </figure>
</div>

<div class="mt-10 text-sm">Bibliothèque de quartier · Cohorte fictive de mars</div>

<!--
- Trois lecteurs sur quatre → retour dans les 30 jours
- Un cercle par personne → dix sans nouvelle visite sur la période
-->

---
layout: default
---

# Du manuscrit à la librairie

<div class="deck-secondary-text font-medium">Calendrier éditorial · Exemple sur quatre mois</div>

<ol class="mt-20 grid grid-cols-4 !list-none p-0">
  <li v-for="step in [
    ['Mars', 'Sélection', 'Retenir le manuscrit et signer le contrat.'],
    ['Avril', 'Révision', 'Valider les corrections avec l’auteur.'],
    ['Mai', 'Impression', 'Approuver les épreuves avant le tirage.'],
    ['Juin', 'Parution', 'Livrer les ouvrages aux libraires.']
  ]" :key="step[0]" class="!m-0 !p-0 !list-none [&:last-child_.connector]:hidden">
    <div class="deck-accent-text text-xl font-semibold">{{ step[0] }}</div>
    <div class="my-5 flex items-center deck-accent-text" aria-hidden="true">
      <span class="h-4 w-4 rounded-full bg-current" />
      <span class="connector h-0.5 flex-1 bg-current" />
    </div>
    <div class="text-2xl font-bold">{{ step[1] }}</div>
    <div class="mt-3 pr-6 text-lg leading-snug">{{ step[2] }}</div>
  </li>
</ol>

<!--
- Un jalon par mois → ordre des validations
- Mai → dernier contrôle avant impression
- Juin → mise en vente
-->

---
layout: default
---

# Quel trajet gagne le plus de temps ?

<div class="deck-secondary-text font-medium">Temps de parcours avant et après le réaménagement · Données fictives</div>

<ComparisonBars
  class="mt-10"
  :rows="[
    { label: 'Gare', before: 30, after: 18 },
    { label: 'Campus', before: 24, after: 20 },
    { label: 'Marché', before: 15, after: 13 },
  ]"
  unit="min"
/>

<div class="mt-8 text-2xl">Vers la gare, le trajet raccourcit de <strong class="deck-accent-text">12 minutes</strong>.</div>

<!--
- Même point de départ → trois destinations
- Gare · 30 → 18 min, gain maximal
- Campus et marché → gains plus modestes
-->

---
layout: default
---

# Simplifier une consigne

<div class="mt-10 text-xl">« Il est demandé aux participants de bien vouloir procéder à la transmission de leur dossier avant le vendredi 12 juin. »</div>

<div v-click class="my-9 flex items-center gap-4 deck-secondary-text font-medium">
  <carbon-arrow-down class="text-3xl" aria-hidden="true" />
  Commencer par le geste attendu, puis préciser l’échéance.
</div>

<div v-click class="text-4xl leading-tight font-semibold">
  Envoyez votre dossier<br>
  <span class="deck-accent-text">avant le vendredi 12 juin.</span>
</div>

<!--
- Première lecture → chercher l’action
- [click] Verbe direct → conserver l’échéance
- [click] Nouvelle version → même information, lecture plus rapide
-->

---
layout: default
---

# Présenter et exporter

- Mode présentateur : `/presenter/` et notes associées aux slides.
- Vue d’ensemble : touche **O**.
- Site statique : `npm run build`.
- PDF : `npm run export` après installation du navigateur nécessaire.

<!--
Les notes sont visibles dans le mode présentateur, pas dans le contenu principal de la slide.
-->
