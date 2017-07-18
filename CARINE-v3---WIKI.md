# Fonctionnement de Django
Va lire le fichier des url de carinev3/urls.py

Ce fichier revoie également à d'autres url dont la première est le dossier raster/urls.py et qui liste la pag d'index de l'application.

Pour démarrer l'appli il faut donc aller sur http://[host]:[port]/raster/


# Notes diverses

**Reste des mots de p dans carinev3/settings.py**

Avoir un dossier raster source

DIR_RASTER = Chemin d'accès vers raster source.

A la fin du nom des rasters nom du type de modèle.

Interface: Droite Sources d'info, à gauche cartes à corriger

- Tester correction raster
- Développer historique des corrections raster (anciennement vu avec JV)
- Développer mignatures et mise à dispo sur serveur WMS
- Générer la carte multipolluants
- Calculer les indices communaux (mode de calcul) rendu json?
- Stats surface et pop exposées
- Graphique global appli avec serveur local, mapserver, serveur web pour stats et questions restantes

