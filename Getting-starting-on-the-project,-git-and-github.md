

Pour utiliser git et gitlab il faut...installer git et gitlab puis les interfacer.

[Edit : page depuis le projet gitlab mais le processus est analogue pour github]


- étape 0: se créer un compte gitlab et demander les droits d'accès à Adrien.


- étape 1: télécharger git depuis leur site internet https://git-scm.com/
une fois git installé, on peut utiliser un terminal de commande "gitbash" qui permet d'exécuter des commandes linux depuis ce terminal (mkdir, touch,cd, ls, pwd, rm, rmdir) ainsi que les commandes git (pull, commit, push).


- étape 2: Se créer un dossier de travail dans Pycharm, depuis lequel tu pourras coder. Noter l'arborescence du dossier de travail. Créer un raccourci git bash et le pointer vers le dossier de travail Pycharm (clic droit sur le raccourci et mettre le chemin du dossier pycharm dans le dossier de destination du git bash "faire démarrer dans").
Si cette étape est bien faite, en ouvrant git bash tu te retrouves dans le dossier de travail (cf image plus haut, mon dossier de travail est "ImageSW_Python".


- étape 3 Démarrer le projet git.

Petite explication -> git est installé sur ton pc, mais il ne regarde pas tout ce que tu fais dans tous les dossiers de ton pc. Il "track" les fichiers dans un dossier de travail. Rejoins ton dossier de travaille depuis le terminal git (avec les commandes linux cd). Puis tape la commande `git init`.
Un traitement se fait. Ensuite tape ls -la -> donne la liste de tous les fichiers et fichiers cachés d'un dossier; Tu verras le fichier caché .git. Cela veut dire que git va maintenant "tracker" les fichiers/dossiers que tu crées depuis le dossier qui continent le .git.
Par exemple si tu crées un Readme.txt qui s'appelle "totoReadm.txt" (en ligne de commande tu tapes "touch totoReadMe.txt"), git pourra dire qu'il y a eu une modification du projet.



(Je t'expliquerai dans un autre point comment rajouter un fichier comme ce txt dans gitlab. Mais pour l'instant il faut le supprimer -> commande : rm totoReadMe.txt)


Le git status t'a peut-être affiché d'autres fichiers tracked. Par exemple en utilisant Pycharm, des dossier comme "venv" ou ".cache" sont créés dans le dossier de travail. Aussi si tu as créé un dossier dans ton dossier de travail, il apparaîtra dans les fichiers trackés. Cependant il faut mettre dans les fichiers trackés uniquement ceux que l'on veut mettre dans le dossier gitlab. Pour arrêter de les tracker il faut les ajouter au fichier .gitignore. C'est à dire qu'il faut écrire le nom du ficher ou dossier non désirer dans le gitignore.
Petit tuto sur .gitignore : https://www.youtube.com/watch?v=0WfDe51pUU0
Si cette étape est bien réalisée, en tapant git status, git te renseigne que tu n'as aucun fichier à ajouter.


- étape 4: Créer un clone du répertoire gitlab
Pour travailler avec gitlab il y a 2 options:

Lorsqu'on démarre de zéro, une fois le projet git créé (le .git), on ajoute l'adresse du projet gitlab comme dépôt lointain. Mais le projet existe déjà et est déjà aujouté sur gitlab. Ce n'est donc pas la manip que tu dois faire.

A ne pas faire mais la manip est la suivante : https://www.youtube.com/watch?v=7p0hrpNaJ14&t=6s



Pour toi il faut donc créer copie/cloner le dossier gitlab dans ton répertoire de travaille,  de ton pc en local. Cette commande te permet basiquement de télécharger tout le contenu du projet gitlab sur ton pc (mais on ne le fait que pour cette fois-ci, la commande pour mettre à jour ton dossier local par la suite est une autre commande que le clone).
Comment faire un clone:
-> Se rendre dans gitlab -> sign in avec ton login et password
-> Rechercher le projet RollingPython -> si je t'ai donné les droits d'accès tu pourras le trouver dans ta recherche.
-> Dans l'onglet "project" du projet sur gitlab. La page web indique une adresse http du projet (cf. image suivante) copier cette adresse http.


-> Ouvrir git bash, il te mène dans le dossier de travaille (celui avec le .git). Puis tape la commande `git clone https:...` avec l'adresse http du projet. Si tout se passe bien tu as télécharger les fichiers du projet gitlab !
-> pour confirmer que l'adresse renseignée est bien celle du dépôt lointain (remote repository ou remote repo) tape la commande `git remote -v`. Le git bash t'affiche alors l'adresse https que tu as renseignée.
-> Pour être sur que tu es bien à jour avec le projet, tape la commande git pull. Elle te permet de mettre à jour ton projet en local en tirant la version projet sur gitlab.


## Récapitulatif des points importants:


`git init` : créer le projet git dans le dossier qui trackera toute modification
`git status` : connaître l'ensemble des modifications faites dans le projet git
.gitignore : fichier qui contient les fichiers/dossiers indésirables du projet
`git clone` : clone du remote repo (les fichiers sur gitlab)
`git pull` : update du dossier local avec la version du remote repo



## 2e partie : finaliser la configuration et envoyer le 1e document à son tour sur la base de
données


- étape 1: Obtenir des accès RSA
Ces accès tirent leur nom de la méthode de cryptage RSA. Cette méthode se base sur la difficulté de décoder une information cryptées avec des nombre premiers. Le cryptage RSA utilise 2 clés une clé publique et une clé privée pour permettre à des utilisateurs de s'échanger des informations cryptées. Les deux utilisateurs s'échangent leurs clés publiques et gardent pour eux leurs clés privées.
ssh = secure shell, est un protocole de communication sécurisé. Il est souvent utilisé sur des machines linux, et aussi dans git.
Générer des clés RSA avec le générateur de clés RSA de git
`ssh-keygen`
Le terminal demande ensuite de renseigner le dossier de sauvegarde (celui par défaut est très bien). De mettre un mot de passe pour protéger l'accès à ce dossier (facultatif à la guise).
Ensuite se rendre dans le dossier de sauvegarde de la clé publique id_rsa.pub (la clé publique uniquement). Copier et coller la dans les settings uitlisateurs de gitlab. Valider cette clé sur gitlab.

- étape 2:
Rattraper les dernières mises à jour du dépôt gitlab avant d'y faire des modifications. L'instructions git pull est en fait un combiné de 2 instructions (git fetch + git merge).
Le git fetch:
`git fetch toto@nomServeur`
Pour tirer le nom du FETCH_HEAD en local (le head est le dernier commit mis sur la branche. Les commit sont mis les uns après les autres comme une chaîne et git prend le head ==dernier commit pour savoir où il en est)
Le git merge:
`git merge FETCH_HEAD`
- étape 3: pull et push

Pour être sûr d'être up-to-date

`git pull origin master`

On tire la branche origin (le master du dépôt git) et on l'ajoute à notre branche local master.
On créer un fichier à ajouter
`touch totoFichier.txt`
On vérifie qu'il est tracé par git, il apparaît comme untracked file avec un git status (en rouge).
`git status`
On l'ajoute à la zone transitoire de git
`git add totoFichier.txt`
explication : pour ajouter des fichier dans le dépôt gitlab on passe par plusieurs étapes. Ajout à la zone de transit avec git add, ajout au dépôt des fichiers en transit avec git commit, puis ajout du commit vers le dépôt gitlab. La zone de transit permet 2 choses, pouvoir faire un ajout tout en ayant une sécurité == le fichier en transit peut être enlevé du transit s'il a été ajouté par erreur. Mais aussi, si on a fait beaucoup de modifications de code, on peut vouloir les ajouter par petits bouts == faire plusieurs commit. i.e Comme un commit passe par un git add, il faut faire alors plusieurs git add.
On construit le commit associé au fichier en transit

`git commit -m "mon premier commit"`

note : l'argument -m est mis pour "message", on renseigne le message "mon premier commit" sur cette contribution. Le message doit être évocateur quand à la modification apportée par celui qui l'ajoute. C'est pourquoi on mettrait plusieurs messages si une modification de code est importante. Un message pour chaque commit qui constitue la modification importante.


On ajoute les commit au dépôt gitlab -> on met en ligne le code

`git push -u origin master`

La base de données gitlab est mise à jour, félicitation!