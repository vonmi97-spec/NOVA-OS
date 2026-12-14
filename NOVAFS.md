# Spécification de NovaFS 2

> Document de travail. Les parties marquées **À DÉFINIR** n'existent pas encore dans le code ou dans la documentation. Ne pas les implémenter avant de les avoir fixées.

## 1. Ce qui est établi

- Le site annonce NovaFS 2 avec : « Tout le disque, fichiers de plusieurs Go, journal contre les coupures de courant. »
- L'image de Nova (`nova-2.18.img`, 28 Mo) est un disque GPT, avec un MBR de protection, une partition EFI et des démarreurs GRUB. Ses chaînes lisibles mentionnent ISO9660 et HFS+ : c'est une image d'installation hybride.
- Les chaînes lisibles de l'image ne contiennent ni « NovaFS », ni « NOVA2 », ni autre signature propre à ce système de fichiers. La partition de données de NovaFS ne se repère donc pas dans l'image livrée.
- Les programmes Nova sont écrits en C et utilisent les fonctions standard de C (voir `DEVELOPPEURS.md`).

## 2. Disque

- **Taille de bloc :** À DÉFINIR
- **Emplacement du superbloc :** À DÉFINIR
- **Numéro magique (identifiant du format) :** À DÉFINIR
- **Version du format :** NovaFS 2 (à confirmer par l'auteur)
- **Format des entiers :** À DÉFINIR (ordre des octets, taille)

## 3. Fichiers

- **Structure d'un fichier (inode ou équivalent) :** À DÉFINIR
- **Adressage des blocs (directs, indirects, extents) :** À DÉFINIR
- **Taille maximale d'un fichier :** à préciser (le site annonce « plusieurs Go »)

## 4. Dossiers

- **Format d'une entrée :** À DÉFINIR
- **Longueur maximale d'un nom :** À DÉFINIR
- **Encodage des noms :** À DÉFINIR

## 5. Droits et métadonnées

- **Stockés :** À DÉFINIR (propriétaire, permissions, horodatages)
- **Ignorés :** À DÉFINIR

## 6. Journal et coupures de courant

- **Ce qui est journalisé :** À DÉFINIR
- **Ordre de validation des écritures :** À DÉFINIR
- **Comportement après une coupure :** À DÉFINIR (rejeu du journal, perte éventuelle)

## 7. Règles pour les applications

- **Opérations permises et interdites :** À DÉFINIR
- **Codes d'erreur renvoyés :** À DÉFINIR (en cohérence avec la bibliothèque C standard, `errno`)

## 8. Vérification

- **Outil de vérification :** À DÉFINIR
- **Image de test de référence :** À DÉFINIR. Elle doit contenir au moins un fichier de plus de 4 Go pour valider le cas annoncé.
