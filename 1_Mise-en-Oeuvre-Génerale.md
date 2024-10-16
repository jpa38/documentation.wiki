- [Mise en oeuvre générale](#mise-en-oeuvre-générale)
  - [Installer GIT](#installer-git)
  - [Configurer Github](#configurer-github)
    - [Pycharm](#pycharm)
    - [VS code](#vs-code)
  - [Cloner un dépot](#cloner-un-dépot)
    - [Pycharm](#pycharm-1)
    - [VS Code](#vs-code-1)
  - [Mise à jour du dépot](#mise-à-jour-du-dépot)
  - [Première configuration](#première-configuration)
  - [Commandes finales](#commandes-finales)
- [Le .gitignore](#le-gitignore)

---

# Mise en oeuvre générale

Dans l'ordre :

## Installer GIT

Installer git : 

   1. Installer Git sur l'ordinateur
      2. Sur windows télécharger https://git-scm.com/downloads et installer le Setup
      3. Sur ChromeOS aller sur le dépot https://github.com/perguth/chromeos-developer-setup
   2. Pycharm
      1. Renseigner le .exe dans Settings ➜ Version control ➜ Git
   3. Visual Studio Code
      1. Installer l'extension https://marketplace.visualstudio.com/items?itemName=GitHub.vscode-pull-request-github
   
            ```bash
         ext install GitHub.vscode-pull-request-github
         ```


## Configurer Github

### Pycharm
1. Aller dans Settings ➜ Version control ➜ Github
2. Ajouter le compte GitHub

### VS code

https://code.visualstudio.com/docs/sourcecontrol/github


## Cloner un dépot

### Pycharm
Créer un nouveau projet depuis Github : 

1. Files ➜ Project form version control ➜ Github
2. Choisir le projet

### VS Code

Dans le répertoire où l'on veut inserer le code :

```bash
git clone url_du_depot_github.git
```


## Mise à jour du dépot

```bash
git add --all; git commit -m "majvscode"; git pull; git push
```

- pull = on récupère les modification
- push = on injecte les modifications

## Première configuration

1. Changer le nom 
   - git config --global user.name "Your Name"
2. Changer l'email
   - git config --global user.email you@example.com
3. Initialiser les changements
   - git config --global push.autoSetupRemote true
4. Ajouter des fichiers
   - git add README.MD
   - git add folder/

## Commandes finales

https://www.hostinger.fr/tutoriels/commandes-git

- Commit (attention pas d'upload)
   - git commit -m "Commentaire"
- Upload
  - git push
- Download
  - git pull
- Restore
  - git restore README.MD

# Le .gitignore

todo