# Architecture technique

## Vue d'ensemble

Le portfolio est actuellement une expérience web statique construite autour d'un document HTML principal. La version auditée ne contient pas de manifeste de dépendances `package.json` à la racine et ne déclare pas de framework front-end.

## Organisation actuelle

- `index.html` : structure HTML, styles CSS, contenus des sections, métadonnées SEO, données structurées JSON-LD et JavaScript d'interaction.
- `README.md` : présentation du portfolio et des projets.
- `robots.txt` : règles destinées aux robots d'exploration et référence du sitemap.
- `sitemap.xml` : URL canonique de la page d'accueil.
- `googlec159586515efb7e2.html` : fichier de vérification Google Search Console.

## Couche de présentation

Les styles sont intégrés dans une balise `<style>` de `index.html`. Ils définissent les couleurs, la typographie, les composants, les transitions et les adaptations responsive.

Les polices web sont chargées depuis Google Fonts. Les visuels observés dans le document HTML sont intégrés sous forme de données Base64.

## Couche d'interaction

Le JavaScript est intégré directement dans `index.html`. Il gère notamment :
- l'état de la navigation lors du défilement ;
- l'ouverture et la fermeture du menu mobile ;
- le changement de thème clair/sombre et sa mémorisation dans `localStorage` ;
- les animations d'apparition via `IntersectionObserver`, avec prise en compte de `prefers-reduced-motion` ;
- l'année affichée dans le pied de page ;
- le curseur personnalisé sur les appareils compatibles.

## Référencement et identité

Les métadonnées HTML, balises Open Graph/Twitter et données structurées Schema.org sont présentes dans le document principal. Les données structurées décrivent le propriétaire du site, le site web et la page.

## Déploiement

Le dépôt indique le site public suivant comme page de démonstration :

https://portfolio-meetly2.vercel.app/

Le déploiement est associé au dépôt GitHub. Toute modification poussée sur la branche de production peut déclencher un nouveau déploiement selon la configuration Vercel du projet.

## Pistes d'évolution

Ces pistes ne décrivent pas des fonctionnalités déjà réalisées :
- séparer les styles et scripts en fichiers dédiés si le projet gagne en complexité ;
- externaliser les images dans des fichiers optimisés plutôt que d'augmenter le poids du HTML avec des données Base64 ;
- ajouter des captures d'écran réelles et un guide de contribution ;
- mettre en place des contrôles automatisés de liens, d'accessibilité et de performance.
