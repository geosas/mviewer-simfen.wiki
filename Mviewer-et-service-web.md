# Introduction

L'objectif principal de l'interface web du projet SIMFEN est d'intéragir avec le service web du même nom permettant la simulation de flux d'eau. Etant donné de la dimension spatiale de ce service (localisation des exutoires, bassins versants, stations de mesures, etc...), un visualiseur de données spatiales était nécessaire. L'utilisation du MViewer a été décidé par rapport à son potentiel d'évolution, ses possibilités et le fait qu'il était déjà employé au sein de l'UMR SAS.

Cependant, le MViewer est un visualiseur cartogrpahique à la base, donc toutes les fonctions pour produire un formulaire, envoyer/recevoir des informations au service web et mettre en forme les résultats a dû être développé dans le cadre de ce projet.

Voici l'ensemble des éléments pour présenter la démarche mise en place et pour pouvoir réutiliser ce code dans un autre cadre.

# Sommaire

* [Prérequis](#prérequis)
* [Méthodologie](#méthodologie)
* [MViewer + service web](#mviewer-+-service-web)
  * [Collecte des données](##collecte-des-données)
  * [Création de la requête POST : MViewer -> service web](##création-de-la-requête-POST-:-MViewer-->-service-web)
  * [Exécution et initialisation du suivi d'une requête WPS](##exécution-et-initialisation-du-suivi-d'une-requête-wps)
  * [Suivi d'un process WPS et traitement du résultat](##suivi-d'un-process-wps-et-traitement-du-résultat)

# Prérequis

* HTML/CSS
* Javascript
* OpenLayers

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
// !! avec jQuery!!
// la valeur dans un input
Start = $("#dateStartWaterFlowSimulation").val();
// la valeur correspondant à la case cochée
DeltaT = $("input[name='deltaT']:checked").val();
// si une case est cochée
InBasin = $("#inBasin").is(":checked");

//===============================================

// !!sans jQuery!!
// Recupere la checkBox
var checkBox = document.getElementsByName("deltaT");
//Identifie la box cochée et recupère sa valeur
for(var i=0; checkBox[i]; ++i){
    if(checkBox[i].checked){
        checkedValue = checkBox[i].value;
        break;
    }
};
// la valeur dans un input
Start = document.getElementById("dateStartWaterFlowSimulation").value;
// la valeur correspondant à la case cochée
DeltaT = checkedValue;
// si une case est cochée
InBasin = document.getElementById("inBasin").checked;
```

Dans certains cas, la collecte de données se fait en 2 temps, c'est-à-dire qu'une requête au service web est effectuée de manière transparente pour l'utilisateur. Par exemple, pour le placement sur le réseau, l'utilisateur va cliquer à un endroit pour récupérer une coordonnée qui va être envoyée à un **process** spécifique du service web afin de corriger cette coordonnée pour placer automatiquement l'utilisateur sur le réseau hydrographique s'il a cliqué à côté de celui-ci. Le visualiseur récupère cette coordonnée corrigée et l'affiche à l'utilisateur. C'est donc cette coordonnée qui sera employée pour effectuer la simulation du débit.

## Création de la requête POST : MViewer -> service web

L'interaction entre le MViewer et le service web s'effectue au travers d'une requête POST. Cette requête contient un ensemble de balises XML que le service web (WPS) sera capable d'interpréter. De ce fait, le respect de la syntaxe de cette requête est primordial. L'envoi d'informations peut également se faire à partir d'une requête GET, cependant, l'avantage de la requête POST est d'être plus explicite qu'une requête GET (correspondant à une simple URL) et permet surtout d'envoyer des données avec un format plus "complexe", tel que des valeurs avec des espaces ou des accents qui ne sont pas conservées lors d'une requête GET (conversion des espaces en %20).

La requête POST possède également 3 paramètres lié au service web WPS :

* lineage : permet de retourner dans le document de sortie les paramètres et valeurs qui ont été renseignés en entrée,
* status : pour retourner le statut de la requête et suivre celui-ci,
* storeExecuteResponse : génère un document XML qui va être mis à jour au fur et à mesure de l'avancement du process. Ce document permet de réaliser une exécution asynchrone avec l'objectif de suivre celui-ci via son URL pour savoir quand celui-ci est terminé pour récupérer le(s) résultat(s).

La fonction qui a été développée pour produire cette requête est la suivante :

```javascript
/*
Dictionnaire ayant pour intérêt d'avoir la clé (correspondant à l'identifiant de l'input) et sa valeur
dans une seule variable. Permet également de rentrer autant de paramètres que possible sans modifier la
fonction de création de la requête POST
*/

// code précédent [...]
var _service = "WPS";
var _version = "1.0.0";
var _request = "Execute";
var _identifier = "calcModel";
var _storeExecuteResponse = true;
var _lineage = true;
var _status = true;

var dictInputs = {
    X: String(_xy).split(',')[0],
    Y: String(_xy).split(',')[1],
    Start: $("#dateStartWaterFlowSimulation").val(),
    End: $("#dateEndWaterFlowSimulation").val()
};

// construit la requete xml POST
_rqtWPS = buildPostRequest(dictInputs, _identifier);

function buildPostRequest(dictInputs, processIdentifier) {
    /*
    Génère le header de la requête
    */
    _xmlRequest = String.format(['<?xml version="1.0" encoding="UTF-8"?>',
        '<wps:{0} xmlns:ows="http://www.opengis.net/ows/1.1" xmlns:wps="http://www.opengis.net/wps/1.0.0" ',
        'xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" version="{1}" service="{2}" ',
        'xsi:schemaLocation="http://www.opengis.net/wps/1.0.0 http://schemas.opengis.net/wps/1.0.0/wpsAll.xsd">',
        '<ows:Identifier>{3}</ows:Identifier><wps:DataInputs>'
        ].join(""), _request, _version, _service, processIdentifier);

    // Split le dictionnaire contenant les paramètres et valeurs
    var dataIdentifiers = Object.keys(dictInputs);
    var dataInputs = Object.keys(dictInputs).map(function (itm) {
        return dictInputs[itm];
    });

    /*
    Génère la partie du XML contenant les paramètres et valeurs
    et l'ajoute au document XML POST. La fonction considère n'avoir
    que des LiteralInputs
    */
    for (var i = 0; i < dataIdentifiers.length; i++) {
        inputXml = String.format(['<wps:Input><ows:Identifier>{0}</ows:Identifier>',
            '<wps:Data><wps:LiteralData>{1}</wps:LiteralData></wps:Data></wps:Input>'
        ].join(""), dataIdentifiers[i], dataInputs[i]);
        _xmlRequest += inputXml;
    }

    /*
    Termine la génération du document en indiquant des paramètes WPS.
    */
    _xmlRequest += String.format(['</wps:DataInputs><wps:ResponseForm><wps:ResponseDocument ',
        'storeExecuteResponse="{0}" lineage="{1}" status="{2}"></wps:ResponseDocument>',
        '</wps:ResponseForm></wps:{3}>'
    ].join(""), _storeExecuteResponse, _lineage, _status, _request);

    return _xmlRequest;
}
```

Ainsi, cette fonction peut être réutilisée pour chaque process du service web SIMFEN étant donné que tous les process s'exécutent de manière asynchrone et utilisent des literalInputs. Pour changer cela, il faudrait ajouter des paramètres à la fonction et rendre variables des balises.

Une fois cette requête générée, il est temps de l'envoyer au service web WPS.

## Exécution et initialisation du suivi d'une requête WPS

L'exécution et le suivi d'une requête WPS s'effectuent avec la **bibliothèque XMLHttpRequest** (ou XDomainRequest sur Internet Explorer). Cette bibliothèque permet également de récupérer le statut de celle-ci et les codes erreurs HTTP (200, 404, etc...) [__documentation__](https://developer.mozilla.org/fr/docs/Web/API/XMLHttpRequest) (mais pas du process WPS qui nécessite un développement spécifique), arrêter une requête dans le cas où le navigateur ne répond plus (timeout) et d'autres fonctions.

**Pour exécuter cette requête, il peut être nécessaire de passer par un proxy** si le serveur WPS n'est pas sur le même domaine que le serveur qui envoie la requête (**cross-domain**). Permettre ce type de requête nécessite de configurer le serveur où se trouve le service web.

Enfin, l'objectif de cette **requête POST est de lancer l'exécution du process** souhaité et de **récupérer l'URL** du document généré par le WPS (compte tenu du paramètre storeExecuteResponse = true) **pour suivre la progression du process et obtenir le résultat de celui-ci**.

Pour **suivre la progression**, la fonction [__setInterval()__](https://developer.mozilla.org/fr/docs/Web/API/WindowTimers/setInterval) est employée pour effectuer une requête sur le document de réponse. Ainsi, le document de réponse est contrôlé toutes les x secondes/minutes/etc... pour vérifier l'avancement. **Cependant, il arrive que lorsque l'intervalle de temps est trop faible par rapport au temps de traitement du process (la simulation d'un débit), certaines requêtes passent en cache dans le navigateur à cause du trop grand nombre de requêtes. Ainsi, les requêtes seront exécutées en arrière-plan jusqu'à obtenir le résultat. Cependant, pour ce type de requête qui aura réussi, la fonction ne sera plus capable de déterminer si le process sera terminé ou non à cause de requêtes encore en cours et qui arrivent dans un ordre totalement aléatoire selon la rapidité du réseau par moment.** De ce fait, à la fonction setInterval() a été rajouté l'objet [__promise__](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Objets_globaux/Promise).

**Employer cet objet a pour objectif de résoudre le problème de requêtes qui se chevauchent durant un traitement asynchrone**. Ainsi, même en mettant un timeout de 1 seconde, si celle-ci mets plus de temps à se résoudre, alors aucune nouvelle requête ne sera exécutée tant qu'une réponse ne sera pas parvenue à l'objet ou bien si le timeout de XMLHttpRequest est atteint.

Ci-dessous, la portion de code nécessaire pour envoyer la requête et suivre l'évolution du process :

```javascript
// Cree la variable xmlrequest
function getXDomainRequest() {
    var xhr = null;
    // sous Internet Explorer
    if (window.XDomainRequest) {
        xhr = new XDomainRequest();
        // autres navigateurs
    } else if (window.XMLHttpRequest) {
        xhr = new XMLHttpRequest();
    } else {
        alert("Erreur initialisation XMLHttpRequests");
    }
    return xhr;
}

// Permet de gérer les requêtes cross-domain
function ajaxURL(url) {
    // relative path
    if (url.indexOf('http') !== 0) {
        return url;
    }
    // same domain
    else if (url.indexOf(location.protocol + '//' + location.host) === 0) {
        return url;
    } else {
        return '/proxy/?url=' + encodeURIComponent(url);
    }
}

function processExecution() {
    // cree l'objet XMLHttpRquest
    _xhrPost = getXDomainRequest();
    // ouvre une connexion POST sur le service web
    _xhrPost.open("POST", ajaxURL(_urlWPS), true);
    // défini un timeout
    _xhrPost.timeout = _timeOut;
    // ajoute un évènement à la requête POST
    _xhrPost.addEventListener('readystatechange', function () {
        // Si la requête est acceptée par le service web, lance le contrôle
        // de la progression
        if (_xhrPost.readyState === XMLHttpRequest.DONE && _xhrPost.status === 200) {
            // Recupere le xml de la reponse et le converti en JSON pour naviguer dedans
            var response = $.xml2json(_xhrPost.responseXML);
            // Recupere l'url de la variable statusLocation correspondant à l'url
            // du document de réponse à suivre
            var statusLocationURL = response.statusLocation;
            // Génère l'objet promise
            var promise = Promise.resolve(true);
            // Début d'écoute du résultat
            _updating = setInterval(function () {
                // permet de gérer l'attente avant de relancer une requete
                promise = promise.then(function () {
                    return new Promise(function (resolve) {
                        // fonction développée pour effectuer le suivi et
                        // qui est appelée tout les x temps jusqu'à ce que la
                        // variable _updating soit clear
                        updateProcess(statusLocationURL, resolve);
                    });
                });
            }, _refreshTime);
        }
    });
    // Envoie la requête
    _xhrPost.send(_rqtWPS);
}

var _urlWPS = "http://wps.geosas.fr/simfen?";
var _updating;

// Construit la requete xml POST
_rqtWPS = buildPostRequest(dictInputs, _identifier);

// Defini l'interval d'actualisation et le timeout d'une requête en ms
_refreshTime = 7000;
_timeOut = 100000;

// Lance la fonction d'exécution (recupère automatiquement
// la variable _rqtWPS
processExecution();
// indique qu'un process est en cours pour empêcher l'utilisateur d'en
// plusieurs de manière consécutive
_processing = true;
// Test pour savoir si le process est terminé (la variable _processing est
// mise à jour en false dans une autre fonction développée plus tard)
if (_processing === false){
    clearInterval(_updating);
}
```

Ainsi, la requête est envoyée, il faut donc maintenant une fonction pour lire l'évolution du traitement et récupérer le résultat pour le mettre à disposition de l'utilisateur.

***REMARQUE***

*Si vous ne souhaitez pas employer la bibliothèque jQuery (nécessaire pour transformer le XML en JSON), il faut alors sélectionner les tags du XML et utiliser les getAttribute, childNodes, children, nodeName, etc... pour naviguer dans le document et récupérer les informations. Cependant, Microsoft EDGE ne parvient pas à identifier les tags se situant avant les ":", faisant que "wps:Status" sera lu comme étant "Status", rendant incompatible le script avec les navigateurs qui ont besoin du préfixe "wps:". Voici un exemple sans jQuery:*

```javascript
var response = _xhrPost.responseXML;
var statusLocationURL = response.getElementsByTagName('wps:ExecuteResponse')[0].getAttribute("statusLocation");
var status = response.getElementsByTagName('wps:Status')[0].childNodes[1].nodeName;
```

## Suivi d'un process WPS et traitement du résultat

Cette dernière fonction est générique dans le suivi du document de réponse et spécifique dans le traitement du résultat. En effet, lorsque le process est identifié comme étant terminé (**ProcessSucceded** ou **ProcessFailed**) alors, dans le cadre de ce projet, l'outputTag est testé pour savoir comment traiter celui-ci.

Seule la partie générique va être présentée dans le code ci-dessous et est la suite de la partie juste avant, pour plus d'informations, veuillez regarder ce [__script__](../customcontrols/waterFlowSimulation.js).

```javascript
function processingBarUpdate(percent, message) {
    // Fonction pour mettre a jour la barre de progression selon les valeurs du wps
    if (percent === 100) {
        // si le traitement est termine, supprime l'animation (via la valeur 0), et met le fond en bleu
        percent = 0;
        $("#processingBar").css("backgroundColor", "#007ACC");
    } else {
        $("#processingBar").css("backgroundColor", "#808080");
    }
    $("#progression").css("width", percent + "%");
    $("#progression").attr("aria-valuenow", percent);
    $("#processing-text").text(message);
}

function getAndSetStatus(response) {
    // Cette fonction permet de mettre a jour l'interface selon le document
    // de réponse
    if (response.Status.ProcessAccepted) {
        processingBarUpdate(5, "File d'attente : veuillez patienter");

    } else if (response.Status.ProcessStarted) {
        // Valeur retournee lorsque que le service WFS permettant de récupérer
        // les stations n'est pas accessible
        if (response.Status.ProcessStarted == "WFS server error"){
            processingBarUpdate(100, "Erreur serveur WFS, relancez le calcul");
            clearInterval(_updating);
            _processing = false;
        } else {
            var percent = response.Status.ProcessStarted.percentCompleted;
            processingBarUpdate(percent, response.Status.ProcessStarted);
        }

    } else if (response.Status.ProcessSucceeded) {
        processingBarUpdate(100, "Terminé");

    } else if (response.Status.ProcessFailed) {
        // Arrête la requete
        processingBarUpdate(0, response.Status.ProcessFailed);
        clearInterval(_updating);

    } else {
        processingBarUpdate(0, "Erreur, actualisez la page");
        clearInterval(_updating);
    }
}

function updateProcess(url, cb) {
    if (_processing) {
        _xhrGet = getXDomainRequest();
        // event pour ne pas reexucter la requete, car le clearInterval() possede un
        // un envoie de trop en cas d'un ralentissement du navigateur
        _xhrGet.addEventListener("loadend", cb);
        _xhrGet.open("GET", ajaxURL(url), true);
        // indique un timeout
        _xhrGet.timeout = _timeOut;
        // si trop de timeout, arrête l'actualisation
        _xhrGet.ontimeout = function () {
            _timeoutCount += 1;
            if (_timeoutCount === 1) {
                clearInterval(_updating);
                }
                _timeoutCount = 0;
                _processing = false;
            }
        };

        _xhrGet.addEventListener('readystatechange', function () {
            if (_xhrGet.readyState === XMLHttpRequest.DONE && _xhrGet.status === 200) {
                // Converti le XML en JSON
                var response = $.xml2json(_xhrGet.responseXML);
                // recupere et met a jour le status du traitement
                getAndSetStatus(response);
                if (!(response.Status.ProcessAccepted) && !(response.Status.ProcessStarted)) {
                    // arrete l'écoute du status puisque le process est terminé
                    clearInterval(_updating);
                    if (response.Status.ProcessSucceeded) {
                        // le comptage n'est pas le meme s'il y a plusieurs outputs
                        var outputsTags = Object.keys(response.ProcessOutputs).map(function (itm) {
                            return response.ProcessOutputs[itm];
                        });
                        var iteration;
                        if (outputsTags[0].length > 1) {
                            iteration = outputsTags[0].length;
                        } else {
                            iteration = outputsTags.length;
                        }

                        for (var i = 0; i < iteration; i++) {
                            var outputTag;
                            if (iteration === 1) {
                                outputTag = outputsTags[0];
                            } else {
                                outputTag = outputsTags[0][i];
                            }

                            if (outputTag.Identifier === "XY") {
                                // inserer fonction specifique
                                _processing = false;

                            } else if (outputTag.Identifier === "StationsAvailable") {
                                 // inserer fonction specifique
                                _processing = false;
                            } else if (etc...){
                                // ...
                            }
                        }
                    }
                }
            }
        });
        _xhrGet.send();

    } else {
        clearInterval(_updating);
        console.log("Fin du traitement");
        _processing = false;
    }
}
```

Ainsi, lors de l'exécution d'un process, un setInterval() est lancé et qui appeler une fonction jusqu'à ce que le process rentre dans un état arrêtant cette boucle. La fonction visant à suivre le process fait également appel à XMLHttpRequest, mais cette fois en effectuant un GET et en ajoutant un event pour s'assurer que l'appel du document de réponse s'est correctement déroulé.

Cette fonction de suivi gère également l'actualiser de l'interface (message, barre de progression).

Une fois le process terminé (d'après un tags), les outputs sont testés afin de savoir quelles actions réaliser.

# Conclusion

Ainsi, la généricité de cet add-on se situe dans :

* la création de la requête POST,
* l'envoi de la requête,
* le suivi du process,
* le traitement du résultat jusqu'à l'identification de l'identifiant de l'output.

Vous pouvez utiliser ces portions de code pour créer votre propre add-on ou bien ajouter un process, en adaptant à minima le code. C'est-à-dire en :

* modifiant uniquement le dictionnaire des inputs en renseignant les clés et valeurs du process visé (et comment capter ces valeurs),
* en mettant une nouvelle condition dans la fonction updateProcess()** pour traiter l'output de la bonne façon.
