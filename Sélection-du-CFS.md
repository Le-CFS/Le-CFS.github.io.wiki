# Le fichier
Le fichier à modifier est localisé ici : [_data/accueil.yml](https://github.com/Le-CFS/Le-CFS.github.io/blob/master/_data/accueil.yml)

# Comprendre le code
```yaml
selection:
  nom: "Sélection du CFS"
  images:
    - titre: "Stages Été"
      titre_img: 
      titre_overlay: 
      src: /assets/images/stages/stageete.jpg
      href: https://www12.iclub.be/myiclub3_CFS_register.asp?ClubID=559&Categorie=4&Groupe=1
      autre_page: oui
      bouton: Inscription
      couleur_bouton: 
```

Ceci est un fichier YAML, il faut donc **TOUJOURS** faire attention à garder sa mise en page intacte. Le nombre d'espace et les tirets sont **très** importants.

## nom
Le titre de la section qui s'affiche sur la page d'accueil.

## images
Liste des stages à la une

### titre
Le nom du stage.

### titre_img
Le nom de l'image. Un nom correct et détaillé améliore l'efficacité du référencement.

### titre_overlay
Si l'on veut que le titre qui s'affiche soit différent que le nom du stage, pour des soucis de place.

### src
L'adresse de l'image qui s'affiche. L'adresse doit commencer par `/assets/images/`.

### href
Lien que le bouton doit ouvrir.

### autre_page
Indique si le lien doit ouvrir un nouvel onglet ou pas.

### bouton
Texte à afficher sur le bouton. Généralement, deux options:
* Inscription
* Plus d'info

### couleur_bouton
Option bonus pas utile pour le moment, permettant de changer la couleur du bouton.