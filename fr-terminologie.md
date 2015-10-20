La terminologie est contenue dans le fichier https://github.com/artmobilis/ArtMobilis/blob/master/terminologie.mm

Ce fichier est une carte mentale au format [[freemind|http://freemind.sourceforge.net/wiki/index.php/Download]]

Une version en ligne de cette carte se trouve sur le site de [[Framindmap|https://framindmap.org/c/maps/93997/public]]

Voici la hiérarchisation des termes (au 20 Octobre 2015)

# Parcours
Un parcours est l'entité globale de l'application.

Un parcours possède : 
- des paramètres
- des POI
- des marqueurs
- du contenu
- des usagers

Parametres d'un parcours : 
- Nom (obligatoire)
- Description (obligatoire)
- Territoire (obligatoire)
  - Paramètres du territoire : 
    - centre
    - limites
- Itinéraire (optionnel)
  - Paramètres de l'itinéraire : 
    - durée
    - distance
    - sens
- Fenêtre temporelle (optionnel)
  - Paramètres de la fenêtre temporelle : 
    - limitée
    - illimitée (par défaut)

## POI
Un POI est un point d'intérêt (Point Of Interest).

Paramètres d'un POI : 
- Nom (obligatoire)
- Description (optionnel)
- Icône (optionnel)
- Image (optionnel)
- Géolocalistation (obligatoire)
- Lien HTTP (optionnel)

## Marqueur
Un marqueur est une entité qui réagit à la réalité augmentée.

Un marqueur peut contenir des contenus (voir plus bas).

Paramètres d'un marqueur : 
- Nom
- Type
  - tag
  - image(s) de référence contenant un descripteur
- Géolocalisation (optionnel)
  - icône
  - coordonnées

## Contenu
Un contenu peut être animé ou non.

Paramètres d'un contenu : 
- Type
  - coordonnées géolocalisées
  - lié à un marqueur
- Format
  - image
    - jpg
    - png
    - gif
  - vidéo
    - avec ou sans canal alpha
  - objet 3d
  - audio
  - script (interaction)

## Usager

Paramètres de l'usager : 
- Icône
- Géolocalisé ou non
- Distance entre l'usager et un POI
- Distance entre l'usager et un marqueur
- Acces au device
  - gyroscope
  - accéléromètre
  - etc...