# Méthodologie

Dans le MViewer, chaque outil correspond à une couche. Celle-ci peut être une couche avec des données spatiales à afficher ou bien un formulaire avec des fonctions. La création d'un outil se fait en 4 étapes :

1. **Créer un fichier .js dans le répertoire "customlayers"** en indiquant un nom explicite, car celui-ci va être réutilisé étant donné qu'il est lié à des fonctions du MViewer.

    ```javascript
    {
    mviewer.customLayers.nom_du_fichier = {};
    mviewer.customLayers.nom_du_fichier.layer = new ol.layer.Vector({
        source: new ol.source.Vector()
    });
    mviewer.customLayers.nom_du_fichier.handle = false;
    }
    ```

    Il est possible de copier-coller ce code en modifiant uniquement le texte correspondant au nom du fichier.
2. **Créer un fichier .html dans le répertoire "customcontrols"**. Le fichier .html va correspondre à l'ensemble du code de mise en page de la couche dans l'interface. Ce fichier doit porter le même nom que précédemment indiqué. Dans le cas présent, ce fichier va correspondre à un formulaire que l'utilisateur va remplir et avec lequel il va interagir. Il n'est pas nécessaire d'ajouter des informations dedans si votre code n'a pas de formulaire ou autres.
3. **Créer un fichier .js dans le répertoire "customcontrols"** qui va correspondre à toutes les fonctions qui seront appelées et employées par le MViewer et par l'outil quand il est chargé. Ce fichier doit porter le même nom que précédemment indiqué. Ce script est le coeur de l'outil, il contient l'ensemble des actions à réaliser. Au minimum, ce fichier doit contenir le code suivant :

    ```javascript
    mviewer.customControls.nom_du_fichier = (function () {
        /*
        * Private
        */

        return {
            /*
            * Public
            */

            init: function () {
            // mandatory - code executed when panel is opened
            }
        };
    }());
    ```

4. **Modifier le fichier de configuration** pour ajouter cette "couche" et la rendre utilisable par le MViewer. Pour cela, il faut créer une balise ```<layer></layer>``` (à intégrer dans une ou des balise(s) ```<themes><theme><group></group></theme></themes>``` ou non). L'attribut **"id"** correspond au nom des fichiers qui ont été indiqués jusqu'à maintenant. Voici un exemple d'un outil qui est ajouté dans le MViewer :

    ```html
    <themes mini="false">
        <theme name="SIMFEN" collapsed="false" id="simfen" icon="fas fa-tint">
            <group name="Fonctions" id="Fonctions">
                <layer id="nom_du_fichier" name="Simulation du débit" visible="true" queryable="false"
                    type="customlayer" opacity="0.8" legendurl="img/blank.gif"
                    url="/customlayers/nom_du_fichier.js"
                    customcontrol="true" customcontrolpath="/customcontrols/"
                    expanded="true">
                </layer>
            </group>
        </theme>
    </themes>
    ```

    Pour plus plus d'informations sur les paramètres à remplir concernant les couches, veuillez lire la documentation du MViewer à cette [__adresse__](https://github.com/geobretagne/mviewer/blob/master/README.md).

Cette méthode est à reproduire pour chaque nouvel outil que l'on souhaite rendre disponible au sein de cette application web.
