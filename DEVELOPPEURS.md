# Développer pour Nova OS

> Document de travail. Les parties marquées **À COMPLÉTER** ne sont pas encore définies par l'auteur. Ne pas s'appuyer dessus tant qu'elles ne sont pas remplies.

## 1. Présentation

Nova OS est un système d'exploitation écrit de zéro, en C et en assembleur, sans Linux en dessous. La version actuelle est la **2.18**.

**Licence.** Nova OS n'est pas un logiciel libre : tous droits réservés. Seul l'auteur peut le modifier ou le diffuser. Les composants tiers gardent leur propre licence (voir `LICENCES-TIERS.txt`).

**Distribution par des tiers.** L'auteur autorise les développeurs tiers à distribuer leurs applications, à condition de respecter la vie privée des utilisateurs.

**À COMPLÉTER :** le détail de cette condition (ce qui est interdit en matière de données personnelles), et ce que les tiers peuvent faire d'autre (vendre, proposer une modification).

## 2. Environnement de test

- Configuration minimale : PC 64 bits, 1 Go de mémoire, USB 2 ou USB 3.
- Image disque : `nova-2.18.img`. Pour l'écrire sur une clé ou un disque, utiliser Rufus en mode **Image DD**.
- Vérification d'intégrité : l'image est décrite dans `nova-maj.txt` (version, taille, SHA-256). Vérifier le SHA-256 avant tout test.

**À COMPLÉTER :** procédure de test en machine virtuelle, si elle est supportée.

## 3. Format d'application

**Système :** Nova OS fonctionne sans Linux en dessous (confirmé par l'auteur).

**Langage :** C (confirmé par l'auteur). Les programmes sont compilés avec `musl-gcc -static`. Ce qui reste à préciser : les appels système propres à Nova, s'il y en a.

**Ce qui est vérifiable dans le dépôt `Nova-Logiciel-` :**
- Les programmes sont des exécutables Linux x86-64 au format ELF. Les sources C (dans `sources/`) sont compilées avec `musl-gcc -static`.
- Les sources n'utilisent que la bibliothèque C standard : `stdio.h`, `stdlib.h`, `string.h`, `time.h` et `sys/random.h`.
- Le paquet jq est un binaire Ubuntu lié dynamiquement à la glibc, avec trois bibliothèques (`libjq.so.1`, `libonig.so.5`, `libm.so.6`).
- Un paquet `.npq` commence par un en-tête texte (`NOVAPAQ1`, `nom:`, une ligne `fichier:` par fichier, `fin`), suivi des fichiers bout à bout. Nova range les programmes dans `/Programmes` et les bibliothèques `.so` dans `/lib`.

**Point à clarifier :** comment Nova exécute ces programmes Linux sans Linux en dessous.

**À COMPLÉTER :**
- structure des fichiers d'une application ;
- fichier de description (nom, version, auteur, dépendances) ;
- point d'entrée ;
- limites de taille et de mémoire.

## 4. Interfaces système (API)

**Interface système :** Nova utilise les fonctions standard de C. Les applications n'ont pas d'appels système propres à Nova : elles passent par la bibliothèque C standard.

**Accès prévus pour les applications :** fichiers, réseau, son et clavier.

**À COMPLÉTER :** pour chacun de ces accès, la liste des fonctions exposées, leurs paramètres et leur retour. Le détail de l'affichage et de la souris n'est pas encore défini.

## 5. Format de fichier NovaFS

Le site annonce NovaFS 2 avec « tout le disque, fichiers de plusieurs Go, journal contre les coupures de courant ».

**Statut :** le format NovaFS n'est pas encore spécifié par écrit.

**À COMPLÉTER :**
- structure du disque (superbloc, tables, journal) ;
- règles de lecture et d'écriture pour les applications ;
- comportement en cas de coupure de courant ;
- outils de vérification, s'ils existent.

## 6. Installation et catalogue

Le site décrit un « catalogue en ligne » où l'on installe un logiciel d'un clic. Le dépôt `Nova-Logiciel-` en est la source : `catalogue.txt` liste chaque logiciel sous la forme `nom|catégorie|taille|description|paquet`, et l'appli **Logiciels** de Nova lit ce fichier et installe les paquets en HTTPS.

Pour ajouter un logiciel : placer le programme dans `programmes/`, ajouter une ligne dans la liste `LOGICIELS` de `faire_catalogue.py`, lancer le script, puis commiter et pousser.

**À COMPLÉTER :**
- comment une application est soumise au catalogue ;
- quelles vérifications sont faites (signature, SHA-256, revue manuelle) ;
- comment les mises à jour d'une application sont publiées.

## 7. Contribuer

**À COMPLÉTER :** comment signaler un bogue, proposer une modification, et qui valide les contributions.

## 8. Exemple minimal

**À COMPLÉTER :** une application « Bonjour » complète, avec les étapes pour la compiler, l'installer et la lancer.
