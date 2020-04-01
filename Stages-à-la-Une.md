# Le fichier
Le fichier à modifier est localisé ici : [_data/accueil.yml](https://github.com/Le-CFS/Le-CFS.github.io/blob/master/_data/accueil.yml)

# Comprendre le code
```yaml
une:
  nom: "Stages à la Une"
  images:
    - name: "Nauti Camp"
      titre_overlay: 
      img: "/stages/nauticampalaune.jpg"
      bouton: Plus d'info
      nouveau: oui
      infos: "Les infos supplémentaires"
      description:  "Description du stage."
      lieu: Espagne - Playa de Aro - Hotel Platja Park
      age: 12-17 ans 
```

Ceci est un fichier YAML, il faut donc **TOUJOURS** faire attention à garder sa mise en page intacte. Le nombre d'espace et les tirets sont **très** importants.

## nom
Le titre de la section qui s'affiche sur la page d'accueil.

## images
Liste des stages à la une

### name
Le nom du stage.

### titre_overlay
Si l'on veut que le titre qui s'affiche soit différent que le nom du stage, pour des soucis de place.

### img
L'adresse de l'image qui s'affiche. L'adresse doit commencer par `/assets/images/`.

### bouton
Texte à afficher sur le bouton. Généralement, deux options:
* Inscription
* Plus d'info

### nouveau
Indique avec un message vert si le stage est nouveau ou pas. Si pas nouveau, laisser vide.

### infos
Donne des infos supplémentaire à la description.

### description
Description du stage, telle que reprise dans les infos sur stage sur iClub.

### lieu
Lieu du stage.

### age
Âge des participants.