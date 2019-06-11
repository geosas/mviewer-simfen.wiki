# Introduction

L'objectif principal de l'interface web du projet SIMFEN est d'intéragir avec le service web du même nom permettant la simulation de flux d'eau. Etant donné de la dimension spatiale de ce service (localisation des exutoires, bassins versants, stations de mesures, etc...), un visualiseur de données spatiales était nécessaire. L'utilisation du MViewer a été décidé par rapport à son potentiel d'évolution, ses possibilités et le fait qu'il était déjà employé au sein de l'UMR SAS.

Cependant, le MViewer est un visualiseur cartogrpahique à la base, donc toutes les fonctions pour produire un formulaire, envoyer/recevoir des informations au service web et mettre en forme les résultats a dû être développé dans le cadre de ce projet.

Voici l'ensemble des éléments pour présenter la démarche mise en place et pour pouvoir réutiliser ce code dans un autre cadre.

# Prérequis

- HTML/CSS
- Javascript
- OpenLayers

# Méthodologie

Voici les étapes composant l'exécution d'un process disponible sur un service web à partir de l'add-on :

1. Collecte des données (formulaire, interaction avec la carte, etc...),
2. Création d'une requête POST d'après ces données,
3. Envoie de la requête au service web,
4. Suivi de l'exécution du process de manière asynchrone (le synchrone est possible selon les temps de traitement),
5. Collecte des résultats,
6. Utilisation des résultats (création d'un fichier, affichage dans un graphique, etc...).

Les fonctions employées à chacune de ces étapes peuvent être réemployée dans d'autres cas, avec une modification plus ou moins importantes selon les étapes. Le code de ces étapes va être présenté en metant en avant les parties génériques.

# MViewer + service web

## Collecte des données

La collecte des données se fait à partir de balises ```<input>``` et d'une intéraction spatiale avec le visualiseur (via OpenLayers) pour récupérer la coordonnée de l'exutoire à simuler ou sélectionner les stations à employer pour la modélisation.