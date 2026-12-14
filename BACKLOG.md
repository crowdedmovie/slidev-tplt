# Backlog

## Vérifications et maintenance

- **Positionnement manuel.** Sur une copie de travail, déplacer et redimensionner une carte, un diagramme et un composant interactif. Vérifier la réécriture de `dragPos`, la persistance après rechargement et le fonctionnement du curseur.
- **Répétition en conditions réelles.** Vérifier les notes et les repères de clic en mode présentateur sur deux écrans. Contrôler la lisibilité en projection et les annotations en direct.
- **Dépendances.** Examiner les résultats de `npm audit`, distinguer les risques selon l’usage et tester les mises à jour compatibles avant de les adopter.

## Pistes à évaluer selon les retours

Ces pistes restent ouvertes. Les retenir lorsqu’une présentation réelle met en évidence un besoin.

- **Composants Vue.** Explorer une comparaison de scénarios ou un graphique filtrable. Prévoir un état initial compréhensible en PDF.
- **Animations.** Tester une transition qui conserve les repères entre une vue globale et un détail. Vérifier que le raisonnement reste lisible par étapes fixes.
- **Layouts.** Si une même composition revient souvent, évaluer un layout réutilisable, par exemple pour une image commentée ou une citation sourcée.
- **Organisation.** Réévaluer l’intérêt d’un index du catalogue, d’une CI ou d’un processus de publication si le volume ou la diffusion du projet évoluent.
