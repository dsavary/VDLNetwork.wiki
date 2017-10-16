
# Utilisation des actions dans QWAT

Lors de l'utilisation d'une action dans QGIS - QWAT, il est **impératif** 
* de sélectionner au préalable la **couche active** sur laquelle on désire exécuter l'action
* de cliquer sur l'objet dans la carte sur lequel on veut exécuter l'action

Il existe 3 méthodes pour déclencher une action dans QGIS: 
* outil actions standard ![action](https://github.com/dsavary/VDLNetwork/blob/master/image/action_formulaire.png)
* outil identifier + clic
* ouvrir le formulaire de l'objet, puis en haut à gauche, clic sur Action / choisir l'action ![action depuis formulaire](https://github.com/dsavary/VDLNetwork/blob/master/image/action_formulaire.png)

## Action "reprise des infos de la mesure" 
* possible sur les hydrants et les introductions
* une mesure doit se trouver sous l'objet réseau
* reprend la coordonnées Z de la mesure et modifie la précision de l'objet

Démo (méthode 1: standard): 
![reprise infos mesures](https://github.com/dsavary/VDLNetwork/blob/master/gifs/reprise_infos_altitude.gif)
Démo (méthode 2: identifier + clic droit): 
![reprise infos mesure méthode 2](https://github.com/dsavary/VDLNetwork/blob/master/gifs/reprise_infos_altitude_methode2.gif)

## Action "mettre en édition les couches principales"
* depuis la couche conduite active 
* clic sur une conduite

Démo : 
![mise en édition plusieurs couches](https://github.com/dsavary/VDLNetwork/blob/master/gifs/edition_toutes_couches.gif)

## Action "archiver une conduite et les éléments connectées"
* clic sur la conduite à archiver
* donner l'année
* ouverture du formulaire de la conduite (statut et année d'archive modifiés, compléter avec le numéro d'affaire)
* les objets connectés (vannes, hydrants, éléments de montages) sont aussi archivés
Pour voir les objets archivés, il faut sauver les changements au préalables, puis utiliser le modèle de représentation "objets archivés" ou cocher les couches du groupe "ARCHIVES ..."

Démo : 
![archiver une conduite](https://github.com/dsavary/VDLNetwork/blob/master/gifs/archives_conduites_elements.gif)
