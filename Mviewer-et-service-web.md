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

Voici la portion de code OpenLayers pour placer l'exutoire sur la carte et récupérer ses coordonnées X,Y :

```javascript
getXY: function () {
    // _draw est une variable du MViewer
    if (!_draw) {
        // Creer l'intéraction pour placer un point
        _draw = new ol.interaction.Draw({
            type: 'Point'
        });
        // lorsque l'utilisateur clique sur la carte
        _draw.on('drawend', function (event) {
            // Recupere la coordonnees X,Y du visualiseur (en 3857) et la converti en 2154
            _xy = ol.proj.transform(event.feature.getGeometry().getCoordinates(),
                                    'EPSG:3857', 'EPSG:2154');
            // Désactive l'intéraction vu que l'utilisateur a cliqué
            mviewer.getMap().removeInteraction(_draw);
            // Défini un template pour formater les coordonnées d'une manière spécifique
            var template = '{x},{y}';
            // Applique le template aux coordonnées
            coord = ol.coordinate.format(_xy, template);

            // Dictionnaire des coordonnées
            var dictInputs = {
                X: String(_xy).split(',')[0],
                Y: String(_xy).split(',')[1]
            };
            // Vide l'objet _draw pour une prochaine utilisation
            _draw = "";
        });
        // Ajoute l'intéraction jusqu'à ce que l'utilisateur clique sur la carte
        mviewer.getMap().addInteraction(_draw);
    }
},
```

Pour récupérer les valeurs dans les balises ```<input>```, une simple commande jQuery est effectué :

```javascript
Start = $("#dateStartWaterFlowSimulation").val();
```

Dans certains cas, la collecte de données se fait en 2 temps, c'est-à-dire qu'une requête au service web est effectuée de manière transparente pour l'utilisateur. Par exemple, pour le placement sur le réseau, l'utilisateur va cliquer à un endroit pour récupérer une coordonnée qui va être envoyée à un **process** spécifique du service web afin de corriger cette coordonnée pour placer automatiquement l'utilisateur sur le réseau hydrographique s'il a cliqué à côté de celui-ci. Le visualiseur récupère cette coordonnée corrigée et l'affiche à l'utilisateur. C'est donc cette coordonnée qui sera employée pour effectuer la simulation du débit.

## Création de la requête POST : MViewer -> service web

L'interaction entre le MViewer et le service web s'effectue au travers d'une requête POST. Cette requête contient un ensemble de balises XML que le service web (WPS) sera capable d'interpréter. De ce fait, le respect de la syntaxe de cette requête est primordial. L'envoi d'informations peut également se faire à partir d'une requête GET, cependant, l'avantage de la requête POST est d'être plus explicite qu'une requête GET (correspondant à une simple URL) et permet surtout d'envoyer des données avec un format plus "complexe", tel que des valeurs avec des espaces ou des accents qui ne sont pas conservées lors d'une requête GET (conversion des espaces en %20).

La fonction qui a été développée pour produire cette requête est la suivante :

```javascript

var dictInputs = {
    X: String(_xy).split(',')[0],
    Y: String(_xy).split(',')[1],
    Start: $("#dateStartWaterFlowSimulation").val(),
    End: $("#dateEndWaterFlowSimulation").val()
};

// construit la requete xml POST
_rqtWPS = buildPostRequest(dictInputs, _getStations);

function buildPostRequest(dictInputs, identifier) {
    // Cree la requete POST du process
    _xmlRequest = String.format(['<?xml version="1.0" encoding="UTF-8"?>',
        '<wps:{0} xmlns:ows="http://www.opengis.net/ows/1.1" xmlns:wps="http://www.opengis.net/wps/1.0.0" ',
        'xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" version="{1}" service="{2}" ',
        'xsi:schemaLocation="http://www.opengis.net/wps/1.0.0 http://schemas.opengis.net/wps/1.0.0/wpsAll.xsd">',
        '<ows:Identifier>{3}</ows:Identifier><wps:DataInputs>'
    ].join(""), _request, _version, _service, identifier);

    // split le dictionnaire contenant les parametres et valeurs
    var dataIdentifiers = Object.keys(dictInputs);
    var dataInputs = Object.keys(dictInputs).map(function (itm) {
        return dictInputs[itm];
    });

    // genere la partie du xml contenant les parametres et valeurs
    for (var i = 0; i < dataIdentifiers.length; i++) {
        inputXml = String.format(['<wps:Input><ows:Identifier>{0}</ows:Identifier>',
            '<wps:Data><wps:LiteralData>{1}</wps:LiteralData></wps:Data></wps:Input>'
        ].join(""), dataIdentifiers[i], dataInputs[i]);
        _xmlRequest += inputXml;
    }

    // termine la generation du document pour une execution asynchrone et contenant le statut et les parametres en entree
    _xmlRequest += String.format(['</wps:DataInputs><wps:ResponseForm><wps:ResponseDocument ',
        'storeExecuteResponse="{0}" lineage="{1}" status="{2}"></wps:ResponseDocument>',
        '</wps:ResponseForm></wps:{3}>'
    ].join(""), _storeExecuteResponse, _lineage, _status, _request);

    return _xmlRequest;
}
```