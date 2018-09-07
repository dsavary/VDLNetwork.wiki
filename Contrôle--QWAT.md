# Contrôle des données dans QWAT - QGIS

## Utilisation du modèle de représentation "Contrôle"

![Modèle Contrôle](https://github.com/dsavary/VDLNetwork/blob/master/image/model_control.png)

Voir la démo ci-dessous :

![Modèle représentation "Contrôle"](https://github.com/dsavary/VDLNetwork/blob/master/gifs/utilisation_model_control.gif)



***


## Utilisation de l'outil de contrôle du plugin "VDLNetwork"

1. Cliquez sur l'icône ci-dessous (plugin VDLNetwork - control tool)

![Outil de contrôle](https://github.com/dsavary/VDLNetwork/blob/master/image/control_tool.png)

2. Dessiner / Digitaliser un rectangle sur une zone de la carte en maintenant le bouton gauche de la souris enfoncé
Contraintes: la zone doit être un polygone, la zone ne doit pas être plus grande que 1 km2

3. Cochez les contrôles à effectuer sur la zone en question. Par défaut, les contrôles principaux a effectués sur la zone sont déjà sélectionnés. Vous pouvez aussi soit tous désélectionner ou tous sélectionner.
Une fois, les contrôles choisis, valider en cliquant sur "ok".

4. Les contrôles s'exécutent sur la zone définie et en cas d'erreurs détectées, celles-ci sont rassemblés dans un groupe nommée "CONTROL" avec la date courante. Chaque contrôle génére une couche (SQL layer) qui s'ajoute au projet QGIS. Par ailleurs, un message apparaît dans le bandeau d'info de QGIS indiquent le nombre d'erreurs. Si aucune erreur n'est détectés, aucune couche n'est bien entendu ajouté au projet.

5. Enfin, si vous corrigez les erreurs sur la couche d'origine, ceci va mettre à jour directement les couches d'erreurs et supprimer la faute. Une fois, les corrections effectuées, nous vous conseillons de relancer le contrôle sur la même zone. Le groupe "CONTROL" est ajouté temporairement au projet, il est préférable de le supprimer dés que la zone a été nettoyée.

Voir la démo ci-dessous :

![Utilisation de l'outil de contrôle](https://github.com/dsavary/VDLNetwork/blob/master/gifs/pluginVDLNetwok_control_tool.gif)




