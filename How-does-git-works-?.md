# Qu'est-ce que git?

Git est un logiciel de versionnage décentralisé. Un logiciel de versionnage permet de travailler sur du code (un logiciel) tout en y permettant certaines fonctionnalités :

- Sécurité : L'accès à la modification du code est géré par des droits d'accès définis par un super utilisateur ou administrateur. Chaque modification est donc rattachée au compte de l'utilisateur ayant fait la modification.
- Mise en commun du code : Quel que soit le type de logiciel de version (centralisé ou décentralisé), le code de l'équipe de développement est mis en commun dans une base de données. Chaque utilisateur peut donc bénéficier du développement des autres membres de l'équipe.
- modification, et sauvegardes : Un historique permet de tracer les différentes contributions (commit) au code (le git log dans git). Une modification peut être ajoutée à la base de donnée (commit et push), et peut être également enlevée de la base de données.
- versionnage : Le versionnage permet de rattaché un label à une version du code (1.0, 1.2, 2.0 etc). Git permet de rattacher un label à une version du code, ainsi on peut retrouver les différentes versions en fonction du besoin.

## Les règles de versionnages :


Il existe plusieurs règles de versionnage.
En développement il est courant de trouver un versionnage à 4 digits w.x.y.z -> ex: 1.0.0.5.
A quoi correspond-il?
On peut aussi l'appeler M.m.r.b -> Majeur mineur révision build.
Le dernier digit z : numéro de build. Le build est une compilation du code (obtenu avec gitlab ou jenkins par exemple) par le poste de production (un ordinateur dédié qui compile des version du code). A chaque modification du code on incrémente le digit z en conséquence. Ainsi on peut tracer une version à la modification près.
Le digit y (facultatif, sans on retrouve une numérotation à 3 chiffres): le numéro de révision. On l'incrémente lors d'une révision de la version. Ce sont des corrections extrêmement mineures comme des oublies de parenthèses, des corrections de fautes  d'orthographe. On les considère comme des modifications de stabilisation du code.
Le digit x : le numéro mineur de version. On l'incrémente lors de l'ajout d'une fonctionnalité au code. Ou correction de bug important. La règle d'or est la compatibilité du code. une version 1.2 doit être compatible avec une version 1.1. Soit compatibilité entre incrémentation du digit mineur.
Le digit w: Modification majeure du code, non compatibilité avec la version précédente.
Règle de versionnage commerciale : Les logiciels du commerce porte un label différent pour le consommateur ou client final. En règle générale une version à 2 digits est utilisé (1.0, 2.5, 2.0). Elle permet de moins perdre le client. De le fixer sur les principaux digits, l'objectif étant de lui rappeler qu'une modification importante à été mise à disposition.
Décentralisé? La particularité de git!


## Centralisé VS décentralisé:


Avant on utilisait des logiciel de versionnage centralisée i.e une base de donnée centrale permet de stocker les modifications supposées stables de chacun des membres de l'équipe de développement. Les plus connus sont ClearCase et Perforce. La sécurité du code est totale, on a qu'à protéger la base de données. Mais 1 seul utilisateur à accès à la base de données en même temps. il demande l'accès, prend ou donne des ressources (pull de code ou push de commit), il prend par exemple une version du code (un long téléchargement depuis la base de données en général). Puis travail sur ce snapshot du code. Et passe l'accès au prochain utilisateur -> lenteur d'utilisation pour l'équipe. De plus le code est très vulnérable. Etant centralisé, il n'existe qu'une seule copie du code. Si la base de données est corrompue, des centaines d'heure de travail sont perdues. Ou si même l'accès à la base de données est perdue pendant x temps, ce temps x est perdu pour tous les utilisateurs -> perte d'argent importante.
Décentralisé : dans ce paradigme, il y a une base de donnée lointaine (le remote depository) sur laquelle tous les utilisateurs soumettent ou prennent (push ou pull) les modifications stables du code. Mais chaque utilisateurs dispose d'une copie de travail du code en local sur son poste de travail. Donc un back-up est possible depuis chaque utilisateur. De plus les utilisateurs, travaillant sur une copie de travail, ne demande pas d'accès fréquemment au remote repository. Git utilise aussi des sytèmes poussés utilisant des clés de hashage (secure hash function ou sha-1 "sha one") pour permettre d'identifier les modifications de code ou l'utilisation des ressources de la base de données. En utilisant ces clé plutôt que les données mêmes, on mimique l'utilisation de pointeurs plutôt que de la donnée même en C ou C++ -> typiquement on augmente drastiquement la vitesse des opérations de modifications de code (push, pull, commit, ...).
note : ce numéro de hashage sha1 est aussi attribué à chaque modification de code (commit). Ce sont les numéros qui apparaissent dans l'hisorique de modification gitlog.

## Les mots clés à retenir:

le commit : contribution unitaire apportée au code par un dev.
le push : modification de la base de données lointaine (remote repo)
le pull  : téléchargement de l'update du code depuis le remote repo jusqu'au repo de travail local (le pc utilisateur).
le remote repository : c'est la base de donnée github, quand on push le code, en allant sur github on peut retrouver les modifications faites sur la base de données.


Sources :
GIT The utimate guide for beginners to learn the basic functionnality of git version control system, Dennis hutten, Amazon Distribution
wikipédia et développer.net pour les règles de versionnage

[Règles de versionnage logiciel](https://www.developpez.net/forums/d22800/general-developpement/langages-programmation/nommer-versions-d-application/)