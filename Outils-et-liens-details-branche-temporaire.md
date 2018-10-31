# Git et branche temporaire

Quelques détails sur la gestion des branches temporaires locales et un aperçu de rebase pour réécrire l'historique du projet.

## Première branche

1. Création du dépôt de test

```
git init
echo "Ligne initiale" > fichier.txt
git add .
git commit -m "Premier commit"
git log --pretty=oneline
6db6d477709b303ad0f9f95f2e3288f42182f617 (HEAD -> master) Commit initial
```

2. Création d'une branche temporaire qui recevra les modifications

```
git checkout -b edits
echo "[branche edits] 1. ajout d'information" >> fichier.txt
git add .
git commit -m "premier commit dans branche edits"
git log --pretty=oneline
b942b1becf43c41d8fc47cf7e81019486b2de200 (HEAD -> edits) premier commit dans branche edits
6db6d477709b303ad0f9f95f2e3288f42182f617 (master) Commit initial

echo "[branche edits] 2. encore moi" >> fichier.txt
git commit -a -m "deuxieme commit dans la branche edits (amend)"
git log --pretty=oneline
ed78b8277ee9d1718a2888043289e813db091751 (HEAD -> edits) deuxieme commit dans la branche edits (amend)
b942b1becf43c41d8fc47cf7e81019486b2de200 premier commit dans branche edits
6db6d477709b303ad0f9f95f2e3288f42182f617 (master) Commit initial

echo "[branche edits] 3. same player shoot again" >> fichier.txt
git commit -a -m "troisieme commit dans la branche edits (amend)"
git log --pretty=oneline
f0d2c25998932e13f01ee7c633c70ec6f7fa7553 (HEAD -> edits) troisieme commit dans la branche edits (amend)
ed78b8277ee9d1718a2888043289e813db091751 deuxieme commit dans la branche edits (amend)
b942b1becf43c41d8fc47cf7e81019486b2de200 premier commit dans branche edits
6db6d477709b303ad0f9f95f2e3288f42182f617 (master) Commit initial
```

3. Report des modifications de la branche "edits" vers master

```
git checkout -B master edits
# Basculement et remise à zéro de la branche 'master'

git log --pretty=oneline
0d2c25998932e13f01ee7c633c70ec6f7fa7553 (HEAD -> master, edits) troisieme commit dans la branche edits (amend)
ed78b8277ee9d1718a2888043289e813db091751 deuxieme commit dans la branche edits (amend)
b942b1becf43c41d8fc47cf7e81019486b2de200 premier commit dans branche edits
6db6d477709b303ad0f9f95f2e3288f42182f617 Commit initial
```

4. Suppression de la branche "edits"

```
git branch -d edits
git log --pretty=oneline
f0d2c25998932e13f01ee7c633c70ec6f7fa7553 (HEAD -> master) troisieme commit dans la branche edits (amend)
ed78b8277ee9d1718a2888043289e813db091751 deuxieme commit dans la branche edits (amend)
b942b1becf43c41d8fc47cf7e81019486b2de200 premier commit dans branche edits
6db6d477709b303ad0f9f95f2e3288f42182f617 Commit initial

cat fichier.txt
Ligne initiale
[branche edits] 1. ajout d'information
[branche edits] 2. encore moi
[branche edits] 3. same player shoot again
```

- A ce moment les modifications ont été reportées sur master mais l'histoire comporte tous les commits intermédiaire

## Deuxième branche

- on réapplique la même technique pour lever les doutes sur le message "Basculement et remise à zéro de la branche 'master'"

```
git checkout -b edits2
vi fichier.txt
# Je change la première ligne en écrivant : "correction de la ligne initiale"
git add .
git commit -m "premier commit sur branche edits2" 

vi fichier.txt
# Je change la 3eme ligne par : "[branche edits] 2. encore moi (en provenance de edits2)"
git commit -a -m "deuxieme commit (amend) de edits2"

git log --pretty=oneline
effd960b7c611109d2b1b9f1791d3ec8de9afbad (HEAD -> edits2) deuxieme commit (amend) de edits2
a03226e21ea11c5bbe00f4b7b54e017a3f08bfd7 premier commit sur branche edits2
f0d2c25998932e13f01ee7c633c70ec6f7fa7553 (master) troisieme commit dans la branche edits (amend)
ed78b8277ee9d1718a2888043289e813db091751 deuxieme commit dans la branche edits (amend)
b942b1becf43c41d8fc47cf7e81019486b2de200 premier commit dans branche edits
6db6d477709b303ad0f9f95f2e3288f42182f617 Commit initial

git checkout -B master edits2
git log --pretty=oneline
effd960b7c611109d2b1b9f1791d3ec8de9afbad (HEAD -> master, edits2) deuxieme commit (amend) de edits2
a03226e21ea11c5bbe00f4b7b54e017a3f08bfd7 premier commit sur branche edits2
f0d2c25998932e13f01ee7c633c70ec6f7fa7553 troisieme commit dans la branche edits (amend)
ed78b8277ee9d1718a2888043289e813db091751 deuxieme commit dans la branche edits (amend)
b942b1becf43c41d8fc47cf7e81019486b2de200 premier commit dans branche edits
6db6d477709b303ad0f9f95f2e3288f42182f617 Commit initial

git branch -d edits2
effd960b7c611109d2b1b9f1791d3ec8de9afbad (HEAD -> master) deuxieme commit (amend) de edits2
a03226e21ea11c5bbe00f4b7b54e017a3f08bfd7 premier commit sur branche edits2
f0d2c25998932e13f01ee7c633c70ec6f7fa7553 troisieme commit dans la branche edits (amend)
ed78b8277ee9d1718a2888043289e813db091751 deuxieme commit dans la branche edits (amend)
b942b1becf43c41d8fc47cf7e81019486b2de200 premier commit dans branche edits
6db6d477709b303ad0f9f95f2e3288f42182f617 Commit initial

cat fichier.txt
correction de la ligne initiale
[branche edits] 1. ajout d'information
[branche edits] 2. encore moi (en provenance de edits2)
[branche edits] 3. same player shoot again
```

- tout se passe comme prévu.

## Comment se débarasser des commits intermédiaires
- **ATTENTION:** N'appliquer cette technique que sur une partie d'histoire qui n'a pas été poussée sur le dépôt distant (ou alors, bien être sûr de ce que ça implique !)

1. rebase de la branche "master" portant sur les n derniers commits (note: dans l'exemple, les 5 derniers)

```
git rebase -i HEAD~5
```

2. choisir "pick" pour le plus vieux commit à prendre en considération et "squash" pour tous les suivants. **note 1:** la liste affichée va du plus vieux au plus récent ; **note 2:** le squash fonctionne toujours d'un commit plus récent vers un plus ancien.

```
pick b942b1b premier commit dans branche edits
squash ed78b82 deuxieme commit dans la branche edits (amend)
squash f0d2c25 troisieme commit dans la branche edits (amend)
squash a03226e premier commit sur branche edits2
squash effd960 deuxieme commit (amend) de edits2
```

3. Réécrire le commentaire final qui sera associé (ici, tous les anciens commentaires ont été supprimés et remplacés par "Rebase des branches")

4. Constater les effets

```
git log --pretty=oneline
6f4d9d5e7e86481f4dd8485a45ce8da7fa28eacb (HEAD -> master) Rebase des branches
6db6d477709b303ad0f9f95f2e3288f42182f617 Commit initial

cat fichier.txt
correction de la ligne initiale
[branche edits] 1. ajout d'information
[branche edits] 2. encore moi (en provenance de edits2)
[branche edits] 3. same player shoot again
```

