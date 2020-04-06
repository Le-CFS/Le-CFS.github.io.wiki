# Le fichier
Le fichier à modifier est localisé ici : [_data/accueil.yml](https://github.com/Le-CFS/Le-CFS.github.io/blob/master/_data/accueil.yml)

# Comprendre le code
```yaml
activites:
  nom: "Nos activités"
  images:
    - titre:  "Stages Enfants"
      titre_img: 
      titre_overlay: 
      src: /assets/images/stages/stagesenfants.png
      href: /stages
      autre_page:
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
L'adresse vers laquelle doit pointer le bouton.

### autre_page
Pour préciser si la page doit s'ouvrir dans un autre onglet du navigateur. Si pas, laisser vide.

### bouton
Texte à afficher sur le bouton. Généralement, deux options:
* Inscription
* Plus d'info

### couleur_bouton
Pour changer la couleur de base du bouton. Pas vraiment utilisé.