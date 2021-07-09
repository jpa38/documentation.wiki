***
---  
<center>
<big><big><big><big><big>
NOTICE D'UTILISATION DU MKDOC
</big></big></big></big></big>
</center>

***
---


# Sommaire


- [Sommaire](#sommaire)
- [Les liens](#les-liens)
- [Installation](#installation)
- [Mise en place](#mise-en-place)
  - [Création du dossier de base](#création-du-dossier-de-base)
  - [Description des éléments crées](#description-des-éléments-crées)
- [Configuration](#configuration)
  - [Fichier mkdocs.yml d'origine](#fichier-mkdocsyml-dorigine)
  - [Fichier mkdocs.yml amélioré](#fichier-mkdocsyml-amélioré)
- [Génération de la documentation](#génération-de-la-documentation)
- [Synthaxe à respecter en Markdown](#synthaxe-à-respecter-en-markdown)
  - [La table des matières](#la-table-des-matières)
  - [Les admonitions](#les-admonitions)
- [Pousser la documentation online](#pousser-la-documentation-online)
  - [Installer WinSCP](#installer-winscp)
  - [Créer le fichier de configuration](#créer-le-fichier-de-configuration)
  - [Créer le fichier d'execution](#créer-le-fichier-dexecution)
  - [Injecter le site web](#injecter-le-site-web)


# Les liens

<!-- Les liens de référence -->
<!--[Plantuml]: https://marketplace.visualstudio.com/items?itemName=jebbs.plantuml "Extension plantuml"-->


<!-- Fin des liens de référence -->

* [Documentation officielle](https://www.mkdocs.org/)

# Installation

Dans le terminal, taper la commande :

```bash
pip install mkdocs
```

# Mise en place

## Création du dossier de base

Dans le dossier projet, Mkdocs va créer un nouveaux dossier nommés `le_nom_de_la_documentation`. Pour ce faire, taper la commande suivante:

```bash
mkdocs new le_nom_du_projet
```

Nous obtenons alors la structure suivante :

    Project's_name
        ├── un_repertoire
        ├── un_autre_repertoire
        ├── le_nom_de_la_documentation
        │    ├── docs
        │    │   └── index.md
        │    └── mkdocs.yml
        └── encore_un_autre_repertoire

## Description des éléments crées

- Index.md
  - Apparaitra comme première page lors de l'ouverture de la doc en html
  - Doit impérativement exister
- mkdocs.yml
  - Contient la configuration de l'export (voir ci dessous)

# Configuration

## Fichier mkdocs.yml d'origine

Il ne contient qu'une ligne :

```yml
    site_name: My Docs
```

## Fichier mkdocs.yml amélioré

```yml

# La documentation se trouve : https://www.mkdocs.org/
# Elle prend en compte Python-Markdown, https://python-markdown.github.io/sitemap.html
# important, créer le fichier index.md


site_name: nom_de_la_documentation # Nom de la documentation
site_description: Description de nom_de_la_documentation # La description
site_author : Auteur   # L'auteur
copyright: © Années Initiales   # Le copyright

# Liste des Sections (à gauche de l'export)
nav:
    - Home: la_page_home.md
    #- About: test.md


use_directory_urls: false   # False pour ouverture en local, sinon True pour hebergement distant

# Theme [mkdocs, readthedocs]
theme:
    name: readthedocs
    highlightjs: true   # Activation de la mise en forme de language dans des block cotes
    # hljs_style: Xcode  #mkdocs theme seulement
    hljs_languages:
        - sql
        #- python
        #- php


# Versionning (si supporté par le theme)
extra:
    version: 0.1

# Emplacement du dossier contenant les documentations (par défaut 'docs')
# Rajouter "..\" par dossier parent
#docs_dir: '..\docs\'
# Emplacement du dossier de sortie (par dafaut 'site')
#site_dir: 'site'

# Les extensionss a considerer
# https://python-markdown.github.io/extensions/
# https://github.com/facelessuser/pymdown-extensions/blob/master/mkdocs.yml
markdown_extensions:
    - admonition:
    # Génération de la table des matières. Inserer [TOC] à l'endroit où elle doit être inserée.
    - toc:
        permalink : true
        title : 'Table de matières'

# admonitions supportées :
    #- attention
    #- caution
    #- danger
    #- error
    #- hint
    #- important
    #- note
    #- tip
    #- warning

```

# Génération de la documentation

Il faut `se placer` dans le repertoire contenant `mkdocs.yml` puis taper :

```cmd
mkdocs build --clean
```

`clean` est permet de nettoyer les fichiers avant, est facultatifs.

L'on peut également monter une commande globale qui ne nécessite pas de se placer avant dans le repertoire voulu :

```cmd
cd c:\le\repertoire\contenant\le\mkdocs_yml & mkdocs build --clean
```

# Synthaxe à respecter en Markdown

## La table des matières

Si l'extension est activée, il faudra taper ceci à l'endroit de l'insertion :
```md
[TOC]
```
A noter que ceci est modifiable. Le mieux est d'intégrer un sommaire en commentaire.

## Les admonitions

La syntaxe à respecter est :
```
!!! nom_de_admonition "Titre_affiché"
    Description de la note
```
Par exemple :

```md
!!! important "Note"
    Il n'est pas necessaire de selectionner le matériel. Tout ce qui est dans le panier sera téléchargé.
```

La liste des admonitions supportées est la suivante :

- attention
- caution
- danger
- error
- hint
- important
- note
- tip
- warning


# Pousser la documentation online

Pour `synchroniser` la documentation au format `web`, nous utilisons `WinSCP`. Une procédure est disponible ici : http://www.tutos.eu/?n=5458

Il faut créer `deux` fichiers :

1. Le fichier `.txt` de `configuration` de WinSCP
2. Le fichier `.bat` qui va `executer WinSCP` avec sa configuration ci dessus.

## Installer WinSCP

Le logiciel est disponible à cette adresse : https://winscp.net/eng/index.php

## Créer le fichier de configuration

1. Créer un fichier nommé `synchro_web_config.txt`
2. Y copier et adapter les éléments ci dessous :

```
# La mise en oeuvre est disponible ici :http://www.tutos.eu/?n=5458
###########################################################
# Remplacer les élements entre les # par les bons éléments.
###########################################################
# ***************************************************************************
# Automatically answer all prompts negatively not to stall
# the script on errors
option batch on

# Disable overwrite confirmations that conflict with the previous
option confirm off

# Connect using a password
# open user:password@example.com
# Connect
#open sftp://MonLogin:Cai6chnv@MonFtp.com -hostkey="ssh-rsa 1024 42:ce:cd:1f:89:0d:24:48:52:ab:e7:f2:57:03:be:93"

###############################################
# open ftp://MonLogin:MonMotDePasse@MonFtp.com
###############################################

# Force binary mode transfer
option transfer binary


# Interface 1
##################################################
cd /www/pyao7depMnx6Zls4dXIpAv3Yb1q
lcd "C:\Drive_Pro\Code\pycadator\docs\build\html"
##################################################

#Copie des données en local
get *.*

#Envoie de données sur le serveur
put *.*

#Effacement des données
#rm *.*


# Disconnect
close

# Exit WinSCP
exit

```

## Créer le fichier d'execution

1. Créer un fichier nommé `synchro_web.bat`
2. Y copier et adapter les éléments ci dessous :

```bat
"C:\le_chemin_pour_atteindre\WinSCP.com" /ini=null /console /script=".\synchro_web_config.txt"
REM ************************************************************************************************************
REM Script permettant de synchroniser la notice vers un site web.
REM
REM Ce script prend en argument le fichier de configuration "synchro_web_config.txt"
```

## Injecter le site web

A ce stade les étapes ci dessus on étés faites.

```cmd
C:\le_chemin_pour_atteindre\synchro_web.bat
```
