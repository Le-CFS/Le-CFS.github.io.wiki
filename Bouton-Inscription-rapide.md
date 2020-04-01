# Le fichier
Le fichier à modifier est localisé ici : [_includes/themes/bootstrap/nav-bar.html](https://github.com/Le-CFS/Le-CFS.github.io/blob/master/_includes/themes/bootstrap/nav-bar.html)

# Comprendre le code
## Version Ordinateur
```html
<div class="desktop top-menu top-menu-inverse">
      <div class="row">
        <div class="col-md-4 offset-md-2">
          <a href="https://www12.iclub.be/myiclub.asp?ClubID=559&LG=FR" class="btn btn-block btn-info-filled" style="margin-top: 15px; color: #fff !important;" target="_blank"><i class="fa fa-sign-in"></i> Se connecter - My CFS</a>
        </div>
        <div class="col-md-4">
          <a href="https://www12.iclub.be/myiclub3_CFS_register.asp?ClubID=559&Categorie=4&Groupe=1" class="btn btn-block btn-info-filled" style="margin-top: 15px; color: #fff !important;" target="_blank"><i class="fa fa-edit"></i> Inscription rapide</a>
        </div>
      </div>
</div>
```

Le bouton Inscription rapide est le deuxième bloc de code :
```html
<a href="https://www12.iclub.be/myiclub3_CFS_register.asp?ClubID=559&Categorie=4&Groupe=1" class="btn btn-block btn-info-filled" style="margin-top: 15px; color: #fff !important;" target="_blank"><i class="fa fa-edit"></i> Inscription rapide</a>
```

### Changer le lien
Lien vers le formulaire pré complété d'iClub
```html
https://www12.iclub.be/myiclub3_CFS_register.asp?ClubID=559&Categorie=4&Groupe=1
```
### Changer l'icône
Les icônes sont disponibles sur [le site de Font Awesome](https://fontawesome.com/icons?d=gallery)
```html
<i class="fa fa-edit"></i>
```
### Changer le texte
Attention à bien laisser un espace avant le texte, histoire que ça donne un meilleur visuel.
```html
 Inscription rapide
```

## Version mobile
```html
<div class="mobile top-menu top-menu-inverse">
  <a href="https://www12.iclub.be/myiclub.asp?ClubID=559&LG=FR" class="btn btn-info-filled" style="margin-top: 15px; margin-left: 5%; color: #fff !important; width: 40%;" target="_blank"><i class="fa fa-sign-in"></i> My CFS</a>
  <a href="https://www12.iclub.be/myiclub3_CFS_register.asp?ClubID=559&Categorie=4&Groupe=1" class="btn btn-info-filled" style="margin-top: 15px; color: #fff !important; width: 40%; float: right; margin-right: 5%" target="_blank"><i class="fa fa-edit"></i> Inscription</a>
</div>
```

Le bouton Inscription rapide est le deuxième bloc de code :
```html
<a href="https://www12.iclub.be/myiclub3_CFS_register.asp?ClubID=559&Categorie=4&Groupe=1" class="btn btn-info-filled" style="margin-top: 15px; color: #fff !important; width: 40%; float: right; margin-right: 5%" target="_blank"><i class="fa fa-edit"></i> Inscription</a>
```

### Changer le lien
Lien vers le formulaire pré complété d'iClub
```html
https://www12.iclub.be/myiclub3_CFS_register.asp?ClubID=559&Categorie=4&Groupe=1
```
### Changer l'icône
Les icônes sont disponibles sur [le site de Font Awesome](https://fontawesome.com/icons?d=gallery)
```html
<i class="fa fa-edit"></i>
```
### Changer le texte
Attention à bien laisser un espace avant le texte, histoire que ça donne un meilleur visuel.
```html
 Inscription
```
