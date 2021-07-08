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

## Cloner un dépot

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

# Le .gitignore

todo