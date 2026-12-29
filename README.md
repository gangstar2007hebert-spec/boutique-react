# Mini-boutique React

## Description

Mini-boutique développée avec React, TypeScript et Vite. Elle permet d'afficher des produits, de les ajouter au panier, de les retirer et de rechercher des produits par nom ou catégorie.

## Installation

```bash
npm install
```

## Lancement du projet

```bash
npm run dev
```

## Comparaison entre les ateliers 1 et 2

### 1. Combien de fois écriviez-vous afficherPanier() ou afficherCatalogue() dans l'atelier 1 ? Et dans l'atelier 2 ?

Dans l'atelier 1, il fallait appeler manuellement les fonctions d'affichage après les modifications. Dans l'atelier 2, React actualise automatiquement l'affichage lorsque l'état change.

### 2. Quels fichiers sont identiques dans les deux ateliers ? Pourquoi ?

Les fichiers `types.ts`, `catalogue.ts`, `outils.ts` et `panier.ts` sont identiques. Ils contiennent les types, les données et les fonctions de calcul, indépendamment de la technologie utilisée pour afficher la boutique.

### 3. Citez un avantage de React que vous avez ressenti, et une difficulté.

Un avantage de React est la séparation de l'application en composants réutilisables et la mise à jour automatique de l'affichage. Une difficulté a été de comprendre les props, les états et la communication entre les composants.