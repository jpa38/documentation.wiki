- [Mise en oeuvre générale](#mise-en-oeuvre-générale)
  - [Installer GIT](#installer-git)
  - [Cloner un dépot](#cloner-un-dépot)
  - [Mise à jour du dépot](#mise-à-jour-du-dépot)
- [Le .gitignore](#le-gitignore)

---

# Mise en oeuvre générale

Dans l'ordre :

## Installer GIT

Installer git : https://git-scm.com/downloads

   1. Installer Git sur l'ordinateur
      2. Sur windows télécharger et installer le Setup
      3. Sur ChromeOS aller sur le dépot https://github.com/perguth/chromeos-developer-setup
   3. Renseigner le .exe dans Settings ➜ Version control ➜ Git

## Configurer Github

1. Aller dans Settings ➜ Version control ➜ Github
2. Ajouter le compte GitHub


## Cloner un dépot

Créer un nouveau projet depuis Github : 

1. Files ➜ Project form version control ➜ Github
2. Choisir le projet

OU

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