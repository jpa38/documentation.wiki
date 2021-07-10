
- [Les liens](#les-liens)
    - [Divers](#divers)
    - [La syntaxe](#la-syntaxe)
    - [Extensions](#extensions)
    - [Icones](#icones)
- [Syntaxe rapide](#syntaxe-rapide)
  - [Les commentaires](#les-commentaires)
  - [Les titres](#les-titres)
  - [Les mises en forme de texte](#les-mises-en-forme-de-texte)
  - [Les listes](#les-listes)
  - [Les notes](#les-notes)
- [Les tableaux](#les-tableaux)
- [Les liens](#les-liens-1)
  - [1.Syntaxe simple :](#1syntaxe-simple-)
  - [2.Syntaxe multilink](#2syntaxe-multilink)
- [Les images](#les-images)
  - [Syntaxe](#syntaxe)
  - [Les tailles](#les-tailles)
  - [Les images de référence :](#les-images-de-référence-)
  - [Un dossier pour toutes les images](#un-dossier-pour-toutes-les-images)
- [Dessins ASCII](#dessins-ascii)
- [Intégration PUML](#intégration-puml)
  - [Création avec une extension visual studio](#création-avec-une-extension-visual-studio)
  - [Création online](#création-online)
  - [Intégration avec Markdowns](#intégration-avec-markdowns)
    - [Exemples](#exemples)
  - [My practice](#my-practice)
    - [Le principe :](#le-principe-)
- [Empecher l'indexation google](#empecher-lindexation-google)
- [Les extensions](#les-extensions)
  - [Markdown All in One (VS Code)](#markdown-all-in-one-vs-code)
    - [Description](#description)
  - [Mardown PDF (VS Code)](#mardown-pdf-vs-code)
    - [Description](#description-1)
    - [Usage](#usage)
    - [Configuration](#configuration)

# Les liens


<!-- Les liens de référence -->
[Plantuml]: https://marketplace.visualstudio.com/items?itemName=jebbs.plantuml "Extension plantuml"


[serveur Plantuml]: http://www.plantuml.com/plantuml/png/SyfFKj2rKt3CoKnELR1Io4ZDoSa70000 "PlantUML Server"


[Material design icons]: https://materialdesignicons.com/


[Material design icons with puml]: https://github.com/Templarian/MaterialDesign "test"


[ACSII]: http://asciiflow.com/ "Dessiner en ASCII"

[tableaux]: https://www.tablesgenerator.com "Générateur de tableau"


<!-- Fin des liens de référence -->

### Divers

* [Table generator](https://www.tablesgenerator.com/markdown_tables)

* Dessiner en [ACSII]

### La syntaxe

  * [Syntaxe du créateur d'origine](https://daringfireball.net/projects/markdown/)
  * [Syntaxe Microsoft](https://docs.microsoft.com/fr-fr/contribute/how-to-write-use-markdown)
  * [Markdown Cheatsheet Github](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet#links)

### Extensions

* [Markdown All in One (plugins visual)](https://marketplace.visualstudio.com/items?itemName=yzhang.markdown-all-in-one)
  
* Extension [Plantuml] visual studio code

* [serveur Plantuml] de démonstration

### Icones

  * [Icônes Finder (Récupération des liens)](https://www.iconfinder.com)
  * [Flaticon](https://www.flaticon.com)
  * [Material design icons]
  * [Material design icons with puml]

# Syntaxe rapide


## Les commentaires
```md
<!--
    Commentaires ici (invisible à l'export)
-->
```
ou utiliser les balises de script
```html
<script>
    Ne s'affichera pas. Utile pour le PUML.
</script>
```


## Les titres
```md
# Titre 1
## Titre 2
### Titre 3
...
###### Titre 6
```


## Les mises en forme de texte


*italique*  
**gras**
```md
*italique*
**gras**
```


## Les listes
```md
+ test
    - test
        * test
```


+ test
  - test
      * test


## Les notes


```md
> Ceci est une note
```
> Ceci est une note


Des notes plus riches peuvent êtres utilisée avec des fonctionnalités Markdig:


```md
> [!NOTE]
> This is a NOTE


> [!WARNING]
> This is a WARNING


> [!TIP]
> This is a TIP


> [!IMPORTANT]
> This is IMPORTANT
```
> [!NOTE]
> This is a NOTE


> [!WARNING]
> This is a WARNING


> [!TIP]
> This is a TIP


> [!IMPORTANT]
> This is IMPORTANT

# Les tableaux

Un générateur de tableau est disponible à cette adresse : https://www.tablesgenerator.com

Par exemple :

```md
| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |
```

# Les liens

Il y a plusieures manière d'insérer un liens.

## 1.Syntaxe simple :

```md
[I'm an inline-style link](https://www.google.com "titre facultatif")
```

## 2.Syntaxe multilink

Si l'on insère le lien à plusieurs endroits il faut le déclarer au début :

```md
<!-- Les liens de référence -->
[le_texte_a_noter]: https://www.google.de "Google deutch"
```

et l'appeler comme ceci :

```md
[le_texte_a_noter]
```

# Les images

## Syntaxe
```md
![text à afficher si image non trouvée](liens de l'image locale/web "Titre")
```


![text à afficher si image non trouvée](www.liens/pourri.png "Titre")


## Les tailles
128 px
![image 128 px](https://cdn3.iconfinder.com/data/icons/tango-icon-library/48/image-x-generic-128.png "128 px")
64 px
![image 64 px](https://cdn3.iconfinder.com/data/icons/tango-icon-library/48/image-x-generic-64.png "64 px")
32 px
![image 32 px](https://cdn3.iconfinder.com/data/icons/tango-icon-library/48/image-x-generic-32.png "32 px")


## Les images de référence :


Cela permet de déclarer son image à un seul endroit dans le code et de l'afficher à plusieurs reprises. Fonctionne avec les liens.


Au début du code, déclarer son image :
```md
[id_a_retenir]: liens\de\image.png  "Le titre"
```
[id_a_retenir]: https://cdn2.iconfinder.com/data/icons/gaming-platforms-logo-shapes/250/origin_logo-32.png  "Origin"


Ce code : 
```md
![Alt text][id_a_retenir] / ![Alt text][id_a_retenir]
```
produira :  
![Alt text][id_a_retenir] / ![Alt text][id_a_retenir]


## Un dossier pour toutes les images

Le dossier qui contient toutes les illustrations générale de la documentation markdown est dans :

```Bash
C:\Drive_Pro\Code\_icon
```
Il faut créer un lien entre ce dossier et une destination, taper dans la console :
```Bash
MKLINK /d chemin_dossier_dans_lequel_copier\nouveau_nom C:\Drive_Pro\Code\_icon
```


# Dessins ASCII 

Site web pour dessiner en ASCII : [ACSII]

Pour l'integrer en markdown, il faut inserer des **tabulations** avant sa forme


    .----.______
    |dossier    |
    |    ___________
    |   /          /
    |  /          /
    | /          /
    |/__________/


Sans tabulation il rendra :


.----.______ |dossier | | ___________ | / / | / / | / / |/__________/


# Intégration PUML


Il ya deux moyen de générer des graphs en markdown :    
  1. Génération en local
  2. Génération dans le cloud

Le site web est : https://plantuml.com/fr/

La génération dans le cloud est multiplateforme est s'adapte au web.


## Création avec une extension visual studio


L'extension dans visual studio code est [PlantUML]. Elle permet de créer et de generer des liens "image".


## Création online


Le serveur officiel de génération est :


http://www.plantuml.com/plantuml/uml/SyfFKj2rKt3CoKnELR1Io4ZDoSa70000


Il permet de créer en ligne son graph et de récuperer l'URL. Un fois l'URL générée, il faut la copiée dans le fichier Markdown.


## Intégration avec Markdowns


Les viewers peuvent générer et afficher des graphs. Malheuresement ils sont incapables de les exportés en html. La génération online rêgle ce problème, les liens images seront gérés par le html.


### Exemples


1. Code intégrés dans le markdown :


```md
    ```plantuml
        @startuml
        Bob -> Alice : hello
        @enduml
    ```
```


```plantuml
@startuml Exemple
skinparam background chartreuse
Bob -> Alice : hello
@enduml
```
*Note: Entre cette ligne est le code block ci dessus, se trouve un diagram non exporté. Il est cependant visible dans la prewiew de l'editeur.*


2. Code gérés par serveur externe :


```md
![test uml](http://www.plantuml.com/plantuml/png/SyfFKj2rKt3CoKnELR1Io4ZDoSa70000 "test uml")
```


![Exemple](https://www.plantuml.com/plantuml/png/0/3SpB2S0W303Gk-0EMQ0Bz51ieOD43Ih63r6XuzVxuvanKUOg3Ez7fJDfDNAg7GKBM7GvI5lLWukR2QsnmTCi71VSd1p12P6OcrQ6gj_F3m00 "Exemple")




On note que le fond de plan du diagram est blanc et que c'est une image au format png.


## My practice
### Le principe :
Au final, le mieux est de d'utiliser les deux méthodes afin de garantir l'export et une maintenance du graph. Nous allons inserer le code puml entre deux balises `details`:
- ~~`-->`~~ (Fonctionne partiellement)
- ~~`<!--`~~ (Fonctionne partiellement)
- ~~`<script>`~~ (Ne fonctionne pas sur Github)
- ~~`</script>`~~ (Ne fonctionne pas sur Github)
- `<details>`
- `</details>`


Nous aurons donc :


```md
' Ci dessous le liens du diagramme pour le HTML
![Alt Text] (Liens du diagramme "titre")


' Ci dessous le code du diagramme (qui apparaitra en déroulé)
<details>
<summary>Un titre si necessaire</summary>


    ```plantuml
        @startuml
        "Code du diagramme"
        @enduml
    ```
</details>
```


### Le cas concret :


Par exemple, dans le fichier .md :


```md
    ![component](https://www.plantuml.com/plantuml/png/0/SoWkIImgAStDKKZEpot8pqlDA-7bIamkoIzIICx91FFoybDI5H8B2dYvKX9B4fCIYrCLKf9ukO3S90LTEuWCa02nOLeSKlDIW6O20000 "component")


    <details>
    <summary>Un titre si necessaire</summary>
        
        ```plantuml
            @startuml "Workflow"


            box "export HTML"
            participant "page html"
            end box


            box "fichier Mardown"
            participant "script html"
            participant liens
            end box


            box "serveur distant"
            participant "Générateur \n Plant UML"
            end box


            "script html" -> "Générateur \n Plant UML" : Envoyé
            "liens" <- "Générateur \n Plant UML" : Retourne


            "liens" -> "page html" : est interprété


            @enduml
        ```
    </detail>


```
Affichera ceci :


![Workflow](https://www.plantuml.com/plantuml/png/0/XP51QiD034Nt1jz1p3uNAA5uKv953I6aP9FDn5RgeMFD8Cj9UYIVmnUBR4BYkj3k1kc__p-Qh17BqjOUp3xmryc7YqcJD3c6AnYyni02wrt-hiEeGbUuQ4d0HFk9K4djTO5KWkeVsCaLbKE6t78PBZH7Yr3Ng8yxFTrvXzJyDcoGpzWob4xRaimDLtr7VSTM1is1OEE7ySTOUcBrCnWMht-Hy09lT0xVVQVWMCl0Sl4FiKK9BHEEQNTeY7aUIqNO23WIvCXz9uD_ccHQK__W1W00 "Workflow")


<details>
<summary>Un titre si necessaire</summary>
    ```


        ```plantuml
            @startuml "Workflow"


            box "export HTML"
            participant "page html"
            end box


            box "fichier Mardown"
            participant "comment html"
            participant liens
            end box


            box "serveur distant"
            participant "Générateur \n Plant UML"
            end box


            "comment html" -> "Générateur \n Plant UML" : Envoyé
            "liens" <- "Générateur \n Plant UML" : Retourne


            "liens" -> "page html" : est interprété


            @enduml
        ```
    ```

</details>


### Génération du liens :

L'extension [Plantuml] permet de genérer le liens du diagrame. Il faut :
1. ~~Selectionner les élements à partir de  *@startuml* jusqu'à *@enduml* (balise @... comprise)~~ Placer le curseur entre les deux balises : *@startuml* et *@enduml*.
2. Lancer le terminal de commande `(Ctrl + Maj + p)`
3. Taper ``plantUML:Export current diagram`` / ``png``
4. Dans la console, récuperer et coller le lien généré.


Cette méthode permet de générer du plantUML en gardant le code dans le fichier tout en restant multiplatform.


### La modification du diagramme :
L'extension [Plantuml] permet d'afficher le diagramme en cours.
Il faut:
1. Selectionner les elements à partir de  *@startuml* jusqu'à *@enduml* (balise @... comprise)
2. Lancer le terminal de commande `(Ctrl + Maj + p)`
3. Taper ``plantUML:Preview Current Diagramm``


Lors d'un clic au milieu d'un diagramme, l'extension se chargera de l'afficher dans une autre fenêtre.
<!--stackedit_data:
eyJoaXN0b3J5IjpbLTIzMzY5MzU3NSwxNTIxNjk3MjM3XX0=
-->


# Empecher l'indexation google


```html
<meta name="robots" content="noindex" />
```
ou encore mieux :
```html
<meta name="robots" content="none" />
```
| Mot-clef                               	| Description                                                                                                                                                             	|
|----------------------------------------	|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| all                                    	| Il n'existe pas de restrictions pour l'indexation ou l'affichage. Remarque : Cette instruction est la valeur par défaut, et il est inutile de l'indiquer explicitement. 	|
| noindex                                	| Ne pas afficher cette page dans les résultats de recherche et ne pas afficher de lien "En cache" dans les résultats de recherche.                                       	|
| nofollow                               	| Ne pas suivre les liens de cette page.                                                                                                                                  	|
| none                                   	| Équivaut à noindex, nofollow.                                                                                                                                           	|
| noarchive                              	| Ne pas afficher de lien "En cache" dans les résultats de recherche.                                                                                                     	|
| nosnippet                              	| Ne pas afficher d'extrait ou d'aperçu de vidéo de cette page dans les résultats de recherche. Une miniature statique (si disponible) restera visible.                   	|
| notranslate                            	| Ne pas proposer la traduction de cette page dans les résultats de recherche.                                                                                            	|
| noimageindex                           	| Ne pas indexer les images de cette page.                                                                                                                                	|
| unavailable_after: [RFC-850 date/time] 	| Ne pas afficher cette page dans les résultats de recherche après la date et l'heure indiquées. La date et l'heure doivent être indiquées au format RFC 850.             	|


Lien : https://developers.google.com/search/reference/robots_meta_tag#handling-combined-indexing-and-serving-directives


# Les extensions

## Markdown All in One (VS Code)

https://marketplace.visualstudio.com/items?itemName=yzhang.markdown-all-in-one


### Description

Fonctionnalitées importantes :

- Table of contents
- ~~Print Markdown to HTML~~
- GitHub Flavored Markdown

## Mardown PDF (VS Code)

https://marketplace.visualstudio.com/items?itemName=yzane.markdown-pdf#markdown-pdfexecutablepath

Attention nécessite Chromium

### Description

Fonctionnalitée importante :

- Print Markdown to HTML


Export file to `PDF`, `HTML`, `JPG`, `PNG`.


### Usage


1. Lancer le terminal de commande `(Ctrl + Maj + p)`
2. Taper `Markdown pdf` → `<cmd>`


### Configuration

Si chromium ne s'est pas installé, on peut le télécharger ici : https://www.chromium.org/getting-involved/download-chromium

Bien paramétrer le path de chromium dans les settings par la suite.

Rajouter ces ligne au fichier de configuration:
```json
{
    "markdown-pdf.convertOnSave": true,
    "markdown-pdf.outputDirectoryRelativePathFile": true,
    "markdown-pdf.type": [
        "html"
      ],
}
```

___

- [Les liens](#les-liens)
    - [Divers](#divers)
    - [La syntaxe](#la-syntaxe)
    - [Extensions](#extensions)
    - [Icones](#icones)
- [Syntaxe rapide](#syntaxe-rapide)
  - [Les commentaires](#les-commentaires)
  - [Les titres](#les-titres)
  - [Les mises en forme de texte](#les-mises-en-forme-de-texte)
  - [Les listes](#les-listes)
  - [Les notes](#les-notes)
- [Les tableaux](#les-tableaux)
- [Les liens](#les-liens-1)
  - [1.Syntaxe simple :](#1syntaxe-simple-)
  - [2.Syntaxe multilink](#2syntaxe-multilink)
- [Les images](#les-images)
  - [Syntaxe](#syntaxe)
  - [Les tailles](#les-tailles)
  - [Les images de référence :](#les-images-de-référence-)
  - [Un dossier pour toutes les images](#un-dossier-pour-toutes-les-images)
- [Dessins ASCII](#dessins-ascii)
- [Intégration PUML](#intégration-puml)
  - [Création avec une extension visual studio](#création-avec-une-extension-visual-studio)
  - [Création online](#création-online)
  - [Intégration avec Markdowns](#intégration-avec-markdowns)
    - [Exemples](#exemples)
  - [My practice](#my-practice)
    - [Le principe :](#le-principe-)
- [Empecher l'indexation google](#empecher-lindexation-google)
- [Les extensions](#les-extensions)
  - [Markdown All in One (VS Code)](#markdown-all-in-one-vs-code)
    - [Description](#description)
  - [Mardown PDF (VS Code)](#mardown-pdf-vs-code)
    - [Description](#description-1)
    - [Usage](#usage)
    - [Configuration](#configuration)