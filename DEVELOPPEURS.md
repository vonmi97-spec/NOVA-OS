# Développer pour Nova OS

> Document de travail. Les parties marquées **À COMPLÉTER** ne sont pas encore définies par l'auteur. Ne pas s'appuyer dessus tant qu'elles ne sont pas remplies.

## 1. Présentation

Nova OS est un système d'exploitation écrit de zéro, en C et en assembleur, sans Linux en dessous. La version actuelle est la **2.18**.

**Licence.** Nova OS n'est pas un logiciel libre : tous droits réservés. Seul l'auteur peut le modifier ou le diffuser. Les composants tiers gardent leur propre licence (voir `LICENCES-TIERS.txt`).

**À COMPLÉTER :** ce qu'un développeur tiers a le droit de faire (écrire une application, la distribuer, la vendre, proposer une modification).

## 2. Environnement de test

- Configuration minimale : PC 64 bits, 1 Go de mémoire, USB 2 ou USB 3.
- Image disque : `nova-2.18.img`. Pour l'écrire sur une clé ou un disque, utiliser Rufus en mode **Image DD**.
- Vérification d'intégrité : l'image est décrite dans `nova-maj.txt` (version, taille, SHA-256). Vérifier le SHA-256 avant tout test.

**À COMPLÉTER :** procédure de test en machine virtuelle, si elle est supportée.

## 3. Format d'application

**À COMPLÉTER :**
- structure des fichiers d'une application ;
- fichier de description (nom, version, auteur, dépendances) ;
- point d'entrée et langage(s) acceptés ;
- limites de taille et de mémoire.

## 4. Interfaces système (API)

**À COMPLÉTER :** liste des services exposés aux applications (affichage, fenêtres, fichiers, réseau, son, clavier et souris) avec, pour chacun, la fonction, ses paramètres et son retour.

## 5. Format de fichier NovaFS

Le site annonce NovaFS 2 avec « tout le disque, fichiers de plusieurs Go, journal contre les coupures de courant ».

**À COMPLÉTER :**
- structure du disque (superbloc, tables, journal) ;
- règles de lecture et d'écriture pour les applications ;
- comportement en cas de coupure de courant ;
- outils de vérification, s'ils existent.

## 6. Installation et catalogue

Le site décrit un « catalogue en ligne » où l'on installe un logiciel d'un clic.

**À COMPLÉTER :**
- comment une application est soumise au catalogue ;
- quelles vérifications sont faites (signature, SHA-256, revue manuelle) ;
- comment les mises à jour d'une application sont publiées.

## 7. Contribuer

**À COMPLÉTER :** comment signaler un bogue, proposer une modification, et qui valide les contributions.

## 8. Exemple minimal

**À COMPLÉTER :** une application « Bonjour » complète, avec les étapes pour la compiler, l'installer et la lancer.
