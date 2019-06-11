# Configuration

L'interface web SIMFEN permet de modifier la langue de l'interface. Cette possibilité a été développée dans le cadre de la rédaction d'un article scientifique nécessitant d'avoir une interface en anglais. Pour cela, il est nécessaire de :

1. disposer d'un fichier .json où toutes les traductions vont être enregistrées afin d'être employées lors du changement de langue ([__translate.json__](../translate/translate.json)). Dans ce fichier, la langue est une clé permettant d'accéder aux textes assignés. Cette clé n'a pas de syntaxe à respecter, à part d'indiquer la même valeur dans le fichier de configuration du MViewer ([__simfen.xml__](../simfen.xml#config-application-translate)) pour que l'interface sache quel mot clé chercher et afficher dans l'interface. Il n'y a aucune limite de langues, il suffit d'en ajouter une dans le fichier .json et d'ajouter sa clé dans le fichier .xml.

2. ajouter dans chaque balises contenant du texte les attributs :

    ```html
    class="lang" key-lang="clé_texte_fichier_json"
    ```

    La **class** ne change pas et permet d'indiquer quels sont les balises qui doivent être modifiées lorsque la langue est changée. L'attribut **key-lang** permet d'indiquer la clé du texte à remplacer dans le fichier .json. Ainsi, pour chaque balises contenant du texte à modifier, il est nécessaire d'ajouter ces deux attributs et d'ajouter dans le fichier .json le texte à renseigner. Il est optionnel d'indiquer le texte directement dans le fichier principal, comme ceci :

    ```html
    <h4 class="lang" key-lang="Bienvenue dans l'interface SIMFEN">Bienvenue dans l'interface SIMFEN</h4>
    ```

    car la première langue indiquée dans l'attribut **translate** dans le fichier de configuration correspondra au premier texte appelé par l'interface. Cela veut dire qu'il est impératif d'indiquer dans le fichier translate ce texte, car lors d'un changement de langue, le texte écrit dans le code de l'interface n'est plus pris en compte. Si vous n'utilisez pas plusieurs langues, il est important d'indiquer le texte directement dans le fichier.

Ainsi, une fois le fichier [__translate.json__](../translate/translate.json écrit, les attributs indiqués dans les fichiers de l'interface et le fichier [__simfen.xml__](../simfen.xml#config-application-translate) configuré, il est possible de modifier la langue de l'interface.

# Fonction de changement de langue

Pour changer la langue, il a été décidé de ne pas utiliser une librairie spécialisée (i18n.js), mais de reprendre son principe. L'intérêt de procéder de cette manière était de limiter les dépendances intégrées au MViewer et le peu de texte à traduire. Ainsi, la fonction suivante a été ajoutée au MViewer :

```javascript
var _initTranslate = function() {
        if (configuration.getConfiguration().application.translate) {
            //identifie les langues presentes, la premiere est celle employée au départ
            langs = configuration.getConfiguration().application.translate.split(",");
            var langitems = [];
                langs.forEach(function(lang) {
                    langitems.push('<li><a href="#" idlang="' + lang + '"></span>' + lang + '</a></li>');
                });
            // ajoute un bouton uniquement s'il y a plus d'une langue
            if (langs.length > 1) {
                var dropdown = ['<li class="dropdown">',
                                    '<a href="#" class="dropdown-toggle" data-toggle="dropdown" role="button" aria-expanded="true">Langue<span class="caret"></span></a>',
                                    '<ul class="dropdown-menu mv-translate">',
                                        langitems.join(""),
                                    '</ul>',
                                '</li>'
                                ].join("");

                if (configuration.getConfiguration().application.showhelp === "true") {
                    $("#help .modal-header").append('<ul class="nav">' + dropdown + '</ul>');
                } else {
                    $(".mv-nav").append(dropdown);
                }

            } else {
                // ajoute le bouton de l'unique langue pour l'activer et y faire reference lors de l'ajout d'elements
                var dropdown = ['<li class="dropdown" style="visibility:hidden;">',
                                    '<a href="#" class="dropdown-toggle" data-toggle="dropdown" role="button" aria-expanded="true">Langue<span class="caret"></span></a>',
                                    '<ul class="dropdown-menu mv-translate">',
                                        langitems.join(""),
                                    '</ul>',
                                '</li>'
                                ].join("");
                $(".mv-nav").append(dropdown);
            }

            $(".mv-translate li a").click(function(e) {
                var language = $(e.currentTarget).text();
                var idlang = $(e.currentTarget).attr("idlang");
                $(e.currentTarget).closest(".dropdown").find(".dropdown-toggle").text(language);
                translate_f(idlang);
            });

            //fonction pour effectuer une traduction en ajoutant une couche (impossible de changer au debut car les textes n'existent pas)
            $(function(){
                $(".mv-nav-item").click(function(e) {
                    var idlang = $(".dropdown a")[0].innerHTML;
                    var layerid = $(e.currentTarget).attr("data-layerid");
                    //attend que la couche soit ajoutees pour la traduire
                    $("#layers-container li").each(function(i){
                        if ($(this).attr("data-layerid")==layerid){
                            translate_f(idlang);
                        }
                    });
                });
            });

            //initialise la langue et recupere les textes
            var _arrLang = {};
            $.ajax({
                url: configuration.getConfiguration().application.translatefile,
                dataType: "text",
                success: function(html) {
                    // must be JSON object
                    _arrLang = JSON.parse(html);
                    //active la première langue
                    $(".mv-translate li a").first().click();
                }
            });

            var translate_f = function(lang) {
                $(".lang").each(function(index, element) {
                    // pour changer un placeholder
                    if ($(this).attr("placeholder")) {
                        $(this).attr("placeholder", _arrLang[lang][$(this).attr("key-lang")]);
                        // pour changer le titre en survol
                    } else if ($(this).attr("title")) {
                        $(this).attr("title", _arrLang[lang][$(this).attr("key-lang")]);
                        // pour prendre en compte le data-original-title de bootstrap
                    } else if ($(this).attr("accesskey")) {
                        $(this).attr("data-original-title", _arrLang[lang][$(this).attr("key-lang")]);
                        // pour prendre en compte le alt d'une image
                    } else if ($(this).attr("alt")) {
                        $(this).attr("alt", _arrLang[lang][$(this).attr("key-lang")]);
                        // pour changer le texte
                    } else {
                        $(this).text(_arrLang[lang][$(this).attr("key-lang")]);
                    }
                });
            };
        }
    };
```
