# Où on trouve des notes et références sur tout ce qui gravite autour du projet

## Wiki
### Retext
- éditeur de text au format Markdown
- **note:** permet d'éditer directement un fichier .md indépendamment de son état dans le dépôt local (par opposition à gollum)
- aperçu dynamique disponible
- **attention:** problème avec la version Fedora 28 (contournement, utiliser pip). Le lancement sort avec une erreur 
```
ModuleNotFoundError: No module named 'markups.mdx_mathjax(enable_dollar_delimiter=False)'
```
- **installation Debian:** préférer l'installation standard `apt install retext`
- **installation Fedora 28:** `python3 -pip install retext --user`(attention: manque sans doute des dépendances qt, ...)
  - **note:** si erreur "/usr/bin/retext: No such file or directory" utiliser l'appel direct `~/.local/bin/retext`

### Gollum
- permet de vérifier le respect du formalisme Markdown et d'avoir un aperçu du rendu avant le push final
- **note:** gollum permet de voir le rendu du wiki **sur les informations commitées**
- lien : [gem gollum](https://github.com/gollum/gollum)
- dépendances : ruby, ruby-devel et libicu-devel (ou équivalent suivant les distribs)
```
[root]
dnf install ruby ruby-devel libicu-devel
[user]
gem install gollum
```

- **note:** ne pas oublier le '-a' du git commit pour amender le précédent commit 
- proposition de workflow pour les pages complexes avec problèmes potentiels (R1: expérimental ! pas tester et pas sûr de ce qui se passe entre l'avant dernière étape et la dernière):

```
git checkout -b mytestedits
edit your files and commit
gollum --ref=mytestedits
git commit -a --amend until you are happy
if you want to keep the changes, git checkout -B master mytestedits
git branch -d mytestedits to clean up
```

- des détails sur cette techniques [ici](Outils-et-liens-details-branche-temporaire)

### vim-markdown
- lien: [gabriele lana markdown](https://github.com/gabrielelana/vim-markdown)
- **notes:** 
  - encadrer un bloc de code par des lignes vides; ne pas mettre une ligne vide dans un bloc de code (problème d'affichage potentiel avec les sauts de page)
  - problème de perfs potentiel au niveau des tableaux... A vérifier

## Jupyter notebook
- permet la création de POC d'algos en ayant dans la même page des commentaires, du code et le résultat de son exécution
- lien : [jupyter](http://jupyter.org/), [nbviewer](https://nbviewer.jupyter.org/) pour interpréter les pages du wiki (cf. plus bas)
- installation : `pip install jupyter (ou python3 -m pip install jupyter)`
- **note sur l'export HTML:** si insertion d'images, elles doivent être présentes avec la même structure là où se trouve le document html.
- **note sur l'export PDF LaTex (en local):** si on veut du pdf il faut tirer des dépendances latex (texlive, texlive-scheme-basic, texlive-titling, texlive-adjustbox, texlive-upquote et texlive-ulem) et pandoc. Deux problèmes pour l'instant a) le code tronqué par la marge droite b) l'affichage du tableau avec la couleur de fond changée en erreur
- **note sur nbviewer:** il me semblait que git permettait le traitement des notebooks. Ca n'a pas l'air d'être le cas quand ils sont présents dans le wiki. Pour l'instant il faut passer par nbviewer...

## GIT
- [git - petit guide de Roger Dudler](http://rogerdudler.github.io/git-guide/index.fr.html)
- Dans un dépôt local il y a 3 entités distinctes : **le répertoire de travail**, **l'index** (qui indique quels sont les fichiers suivis par git ; mis à jour avec `git add`) et la **HEAD** qui correspond à l'état du dépôt au moment du dernier commit.
- La base (toutes les commandes sont à faire dans le répertoire de travail :
  - copier le dépôt distant vers local : `git clone https://github.com/hern42/SpaceBanner.git` (wiki: https://github.com/hern45/SpaceBanner.wiki.git)
  - tirer les dernières modifications du dépôt distant vers le dépôt local `git pull`
  - ajouter tous les fichiers (récursion) à l'index : `git add .` (ou cibler un fichier spécifique)
  - commiter les modifications dans le HEAD du dépôt local : `git commit -m "<commentaire>"`
  - amender le dernier commit avec des nouvelles modifications : `git commit -a -m "<nouveau commentaire>"` (ou git commit -a pour modifier le commentaire existant). **note:** permet d'apporter des corrections à la dernière validation **_AVANT_** de pousser les modifications au dépôt distant
    - **ATTENTION:** éviter absolument les `git push <remote> <branch> --force` ! cf. [ce lien](https://stackoverflow.com/questions/179123/how-to-modify-existing-unpushed-commits) et [celui-ci](https://help.github.com/articles/changing-a-commit-message/)
  - pousser les modifications validées du dépôt local sur le dépôt distant : `git push origin master` (ou origin <branche\>)
  - annuler des changements locaux et remplacer par les dernières modifications commitées (le HEAD local) `git checkout -- <fichier>` (ou .)
  - annuler tous les changements locaux (y compris ceux validés localement) `git fetch orign` puis `git reset --hard origin/master`
  - les branches:
    - **créer** une nouvelle branche ET **basculer** sur celle-ci (elle devient la branche active du dépôt local) `git checkout -b <branche>`
    - changer de branche `git checkout <branche>
    - supprimer une branche `git branch -d <branche>`
    - envoyer une branche sur le dépôt distant `git push origin <branche>`
    - fusionner une branche avec la branche active `git merge <branche>` (note: si problème, correction manuelle puis `git add <fichier>` pour le marquer comme fusionné)
    - diff sur deux branches `git diff <source> <cible>`
    - cf. gollum pour une utilisation de branches temporaires
  - consulter la log des commits `git log --pretty=oneline` ou `git log --pretty=format:"%h - %an, %ar : %s"`
  - **ATTENTION:** "rebase" ou comment flinguer un dépôt à la moindre erreur :). cf. [ici](https://fr.atlassian.com/git/tutorials/merging-vs-rebasing), [là](https://www.miximum.fr/blog/git-rebase/) et [encore là](https://delicious-insights.com/fr/articles/bien-utiliser-git-merge-et-rebase/) avec cette remarque Ô combien importante de l'auteur(e) _"les autres, c'est aussi vous dans 2 mois"_. [ici aussi](https://git-scm.com/docs/git-rebase)
  - toujours sur rebase un [lien très intéressant](https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History)

### tig
- client ncurses pratique pour jeter un oeil sur l'historique et les branches
- liens : [tig](https://jonas.github.io/tig/) (installation via repos ou à la mano depuis les sources), quelques infos ici [tig la console pour git](https://blog.wescale.fr/2017/10/25/tig-la-console-pour-git/)
- plugin **vim**: [tig-explorer](https://github.com/iberianpig/tig-explorer.vim)
- plugin **nvim** : [vim-tig](https://github.com/codeindulgence/vim-tig), [neovim](https://neovim.io/) _qui, soit dit en passant, se plante toujours comme vim sur le fameux test "1000000aaoeu^["_ (cf. [vim_sucks](http://www.galexander.org/vim_sucks.html)

### gitv (vim plugin)
- opérations de base directement dans vim
- liens : [gitv](https://github.com/gregsexton/gitv) qui dépend de [fugitive](https://github.com/tpope/vim-fugitive)
