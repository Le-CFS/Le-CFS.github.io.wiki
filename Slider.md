# Le fichier
Le fichier à modifier est localisé ici : [_data/accueil.yml](https://github.com/Le-CFS/Le-CFS.github.io/blob/master/_data/accueil.yml)

# Comprendre le code
```yaml
slider:
  active:
    titre: Stages d'été
    src: /assets/images/slider/accueil/stagesete.jpg
    href: https://www12.iclub.be/myiclub3_CFS_register.asp?ClubID=559&Categorie=4&Groupe=1
  autres:
    - titre: Défis de confinement
      src: /assets/images/slider/accueil/confinement.jpg
      href: https://www.facebook.com/CFSasbl/
    - titre: 
      src: 
      href: 
    - titre: 
      src: 
      href: 
```

Ceci est un fichier YAML, il faut donc **TOUJOURS** faire attention à garder sa mise en page intacte. Le nombre d'espace et les tirets sont **très** importants.

## Image d'accueil / active
C'est l'image que les gens verront lorsque la page se charge.
```yaml
  active:
    titre: Stages d'été
    src: /assets/images/slider/accueil/stagesete.jpg
    href: https://www12.iclub.be/myiclub3_CFS_register.asp?ClubID=559&Categorie=4&Groupe=1
```
### titre
Le nom de l'image. Un nom correct et détaillé améliore l'efficacité du référencement

### src
Adresse de l'image dans les fichiers. Doit commencer par `/assets/images` .

### href
Lien vers lequel les utilisateurs vont arriver en cliquant sur l'image. Le lien s'ouvre automatiquement vers un nouvel onglet.

## autres
### titre
Le nom de l'image. Un nom correct et détaillé améliore l'efficacité du référencement.

### src
Adresse de l'image dans les fichiers. Doit commencer par `/assets/images`.

### href
Lien vers lequel les utilisateurs vont arriver en cliquant sur l'image. Le lien s'ouvre automatiquement vers un nouvel onglet.