
***
---  
<center>
<big><big><big><big><big>
<h>NOTICE D'UTILISATION DU PLANTUML</h>
</big></big></big></big></big>
</center>

***
---


# Sommaire

- [Sommaire](#sommaire)
- [Les liens](#les-liens)
- [Syntaxe rapide](#syntaxe-rapide)
  - [Les commentaires](#les-commentaires)
  - [Les packages](#les-packages)
  - [Généralités autour du diagram](#généralités-autour-du-diagram)
    - [Titre](#titre)
    - [Pied de page](#pied-de-page)
- [Les images](#les-images)
- [Les couleurs](#les-couleurs)
- [Création online](#création-online)
- [Les couleurs](#les-couleurs-1)
- [Icones d'autres libraries](#icones-dautres-libraries)
  - [Généralités](#généralités)
  - [Intégration Google Material Icons](#intégration-google-material-icons)
    - [Le principe](#le-principe)
    - [Exemple](#exemple)
  - [Office Icons for PlantUML](#office-icons-for-plantuml)
    - [Principe](#principe)
    - [Exemple](#exemple-1)

# Les liens

<!-- Les liens de référence -->
[Plantuml]: https://marketplace.visualstudio.com/items?itemName=jebbs.plantuml "Extension plantuml"

[serveur Plantuml]: http://www.plantuml.com/plantuml/png/SyfFKj2rKt3CoKnELR1Io4ZDoSa70000 "PlantUML Server"

[Material design icons]: https://materialdesignicons.com/

[Material design icons with puml]: https://github.com/Templarian/MaterialDesign "test"

[Icone office]: https://github.com/Roemer/plantuml-office "Office Icons for PlantUML"


<!-- Fin des liens de référence -->
 
* Le guide de référence : http://pdf.plantuml.net/PlantUML_Language_Reference_Guide_fr.pdf 
* Extension [Plantuml] visual studio code
* [serveur Plantuml] de démonstration
* Google Materiel Design:
  * [Material design icons]
  * [Material design icons with puml]
* [Icone office], Office Icons for PlantUML



# Syntaxe rapide

## Les commentaires
Rajouter une apostrophe au début du commentaire:
```
' Ceci est un commentaire
```
## Les packages

Un package peut prendre differentes formes comme valeur Node, Rectangle, Folder, Frame, Cloud et Database soit :

![Exemple modele paquet](https://www.plantuml.com/plantuml/png/0/bTAn2i8m40RWlT1tEF8SfHIgZWxEBcTo5359QvE08BwxbuHMufOi_t7mVzoGmNbSVJ0QnF55Pj44PbR4iU0pa1Tjiw1yu4HmvZrqNOo-XtVR03-fqJaG8yaxaFCGBENTrO92wtYHYWBQvlEpBYGzsab7S9_hrBqc2laqQqKhitceCtFd3rpHn3DJLdAnKcgZdeDYBMMTbYgbTa2FDtJnl6siCxTMPWUoYh_25m00 "Exemple modele paquet")

Est généré avec ce code

```
    ```plantuml
    @startuml "Exemple modele paquet"
    package Node <<Node>> {
        class "Ceci est une class\n dans un Node" 
    }
    package Rectangle <<Rectangle>> {
        class "Ceci est une class\n dans un Rectangle"
    }
    package Folder <<Folder>> {
        class "Ceci est une class\n dans un Folder"
    }
    package Frame <<Frame>> {
        class "Ceci est une class\n dans un Frame"
    }
    package Cloud <<Cloud>> {
        class "Ceci est une class\n dans un Cloud"
    }
    package Database <<Database>> {
        class "Ceci est une class\n dans un Database"
    }
    @enduml
    ```
```

## Généralités autour du diagram

### Titre
```puml
    @startuml
    title Ceci est un titre
    @enduml
```
### Pied de page
```puml
    @startuml
    center footer Pied de page
    @enduml
```

# Les images
```
todo
```

# Les couleurs

![Alt text](http://s.plantuml.com/imgw/color-fromhwo8.png "Les couleurs")
[Lien](http://s.plantuml.com/imgw/color-fromhwo8.png)


# Création online

Le serveur officiel de génération est :

http://www.plantuml.com/plantuml/uml/SyfFKj2rKt3CoKnELR1Io4ZDoSa70000

Il permet de créer en ligne son graph et de récuperer l'URL.

# Les couleurs

http://plantuml.com/fr/color

http://s.plantuml.com/imgw/color-b2lhh33u.png

# Icones d'autres libraries
## Généralités

Dans le document, dans l'ordre :
1. Déclarer le common
```
!include <nom_de_le_librairie/common>
```
2. Déclarer les differents icones
```
!include <nom_de_le_librairie/le_nom_de_mon_icon>
```
3. Contruire l'instance avec ses parametres
```
le_nom_de_mon_icone(couleur, taille, nom, model_paquet, titre){

}
``` 
Model_paquet correspond aux packages PlantUML, voir

## Intégration Google Material Icons
### Le principe
Pour trouver le nom des icones, deux sites :
  1. [Material design icons with puml] dans le répertoire  MaterialDesign / icons / svg / se trouve les differentes icones disponible.
  2. [Material design icons] (le pavé n'y marche pas)

__Important : Remplacer les '-' par des '_' dans les noms__

Au début du document il faut mettre :
```
!include <material/common>
```
Puis la liste de ses icones trouvés :
```
!include <material/le_nom_de_mon_icon>
```
Pour centrer les icones, ne pas oublier la commande
```
skinparam defaultTextAlignment center
```
Par la suite il faut créer son icone avec ses parametres (ne pas oublier **MA_** au début et les **{ }** à la fin) :
```
MA_le_nom_de_mon_icone(couleur, taille, nom, model_paquet, titre){

}
```
_Note: Modele packet peut prendre comme valeur Node, Rectangle, Folder, Frame, Cloud, Database._ soit :

![Exemple modele paquet](https://www.plantuml.com/plantuml/png/0/SoWkIImgAStDKL1ohKZDBSX9LSZDJqa5KWM9XQMf9KgyN0M9oTc9wQaAVa1n1HiR46Ldfr3DorMBa0jAJIv9p4lF0Ic0ip5KkUNdfAGM0PL069ZoHOcv81F0D8QiSqv-QGfG5anZoBeabYGc9HQ3jCEOS3KEgNafG2y20000 "Exemple modele paquet")
<!--
```plantuml
@startuml "Exemple modele paquet"
package Node <<Node>> {
}
package Rectangle <<Rectangle>> {
}
package Folder <<Folder>> {
}
package Frame <<Frame>> {
}
package Cloud <<Cloud>> {
}
package Database <<Database>> {
}
@enduml
```
-->

### Exemple
![Exemple Material design](https://www.plantuml.com/plantuml/png/0/VP71IiD048RlWRp3c8iAAU9TGaCQBpODb2fu2jlTgIoTtIsx4wc83-Hp-69kezAYmRqjytyp_ym_3ImyzuOWg_TeTeJG24Ql1O72e9zibYPfSZxxU9Sal63jxA40MZgB8KtEj9NKAuGRyyrTIMUCiyLeRUD8eU-CUyPnWP3IzPOxGUZvVyaMNuh1N6j1ecMFG2VEmbRRNRHiej-Dw8bNkEUIuaecYWS2_S1NpWRslVopN5Dsj-ryLY-xfdseBzRKOmxNEIZjSrWu5NyPO-3i4bxJv6q0ogfgxnUhhfpNozKH4HGnmM8jmWyLZc-imLtzU89BcSFNyNxF74k7DDheF_g4IH5dfqdCSrB4BWVz5AsAaNy2 "Exemple Material design")

Est généré avec ce code :

```
    ```plantuml
    @startuml "Exemple Material design"

    'Déclaration des icones
    !include <material/common>
    !include <material/folder_move>
    !include <material/account_alert>
    !include <material/account_key>

    'On centre les icones
    skinparam defaultTextAlignment center

    'Construction des icones
    MA_FOLDER_MOVE(blue, 1, dir, Node, "test") {
    }
    MA_ACCOUNT_ALERT(blue, 1, al, database, "testsssssssssss") {
    }
    MA_ACCOUNT_KEY(blue, 1, acc, folder, "test") {
    }

    'Déclaration des liens
    dir -> al
    al ->acc

    @enduml
    ```
```
## Office Icons for PlantUML
### Principe

Les icones se trouvent ici : [Icone office]

Au début du document il faut mettre :
```
!include <tupadr3/common>
```
Puis la liste de ses icones trouvés :
```
!include <office/nom_de_l'icone>
```
Note: _ne pas oublier **office/** au début_


### Exemple

![Exemple Icone office](https://www.plantuml.com/plantuml/png/0/TL7RIiD047qN_8UrBrQevC7NKfecMosK19eglYsRtKbTtCo6lKX0_22_mnzpquXAqNcPopbdECCidUVMXrQJ2UsXxJIGZJ08n3ID4Z0vFoCnBlEFTw6vvLuP918SKGF9ZUY5Gg6313BteUFItYJ2jAt1nIayxamgi2zWNIAvvpLtmDnny1yzqoP8buWXCUZ54yS3C8DQ8KJDbyCIYG3q5eW-iUUU5NRHUnkDDpneluVUfreTi8s2emhizvxCeFCsY3ylBTThbgVxT9LMb5Lqzq1tKrdFyjNLwqXu--5bs_8-P_GnkqkBMyhAOhifw5HeEVFW_2_1MCXwVhs8wD0l0MLyoIS0 "Exemple Icone office")

Est généré avec ce code:

```
    ```plantuml
        @startuml "Exemple Icone office"
            'Déclaration des icones
            !include <tupadr3/common>
            !include <office/Servers/database_server>
            !include <office/Clouds/cloud_exchange_online>

            'On centre les icones
            skinparam defaultTextAlignment center

            'Construction des icones
            OFF_DATABASE_SERVER(db,DB){
            }
            OFF_CLOUD_EXCHANGE_ONLINE(cld,test){
            }

            db<->cld

        @enduml
    ```
```
