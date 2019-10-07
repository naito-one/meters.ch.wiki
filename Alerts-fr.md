La page [Alertes](./Alerts-fr) permet aux clients de voir, éditer, ajouter et supprimer des alertes.

[![Capture de la page Alertes](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/alerts.png)](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/alerts.png)

> Sur un compte neuf, vous n'aurez aucune alerte.

## Éditer l'alerte

Pour éditer une alerte, vous pouvez cliquer n'importe où entre son nom et l'icône d'édition à droite.

Une popup d'*édition* apparaîtra. Ses options sont décrites ci-dessous, car elle est similaire à la popup de *création*

## Supprimer l'alerte

Pour supprimer une alerte de manière définitive, cliquez sur l'icône de poubelle à sa droite.

Il vous sera demandé de confirmer l'action en cliquant à nouveau sur la poubelle, devenue rouge.

[![Capture de la confirmation de suppression](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/alerts-delete.png)](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/alerts-delete.png)

Cliquez n'importe où d'autre dans la page annulera la suppression, et l'icône de poubelle redeviendra normale.

## Nouvelle alerte

Cliquer sur le bouton *Nouvelle alerte* ouvrira une popup. Ses options sont décrites ci-dessous.

## Options de la popup

[![Capture de la popup d'Objectif](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/alerts-popup.png)](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/alerts-popup.png)

Cette popup peut être fermée en cliquant sur *Annuler*, en cliquant sur l'arrière-plan noirci, ou en pressant la touche *ESC*.

### Sonde thermique

Cliquer sur le champ texte *Rechercher une ressource* ouvrira un menu déroulant. En écrivant dans le champ texte, vous pouvez rechercher une ressource spécifique.

> Veuillez noter que seules les ressources de *Température* sont incluses dans ce menu déroulant.

Pour sélectionner une ressource, cliquez dessus. Le contenu du champ texte sera remplacé par le nom de la ressource.

Lorsque vous avez tapé quelque chose, une icône de retour en arrière apparaît à droite du champ texte. Si vous cliquez sur cette icône, le champ texte sera vidé.


[![Capture du contrôle de recherche](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/alerts-popup-search.png)](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/alerts-popup-search.png)

> Une ressource est requise pour la création d'une alerte. Tant que vous ne l'aurez pas choisie, le bouton *Valider* restera grisé.

### Températures attendues

Vous pouvez définir l'étendue des températures attendues de la sonde.

Ces valeurs sont inclusives. Si vous définissez le minimum à 14°C, 14°C sera considéré comme normal.

### Tolérance

La tolérance défini pendant combien de temps la sonde doit relever des valeurs hors de l'étendue donnée avant qu'une alerte ne soit envoyée.

Ceci est utile dans le cas où vous ne considérez la température qu'un problème sur une longue durée, ou si elle fluctue beaucoup.

La tolérance peut être soit :

- Aucune
- Durant: un nombre d'heures défini

Si vous choisissez *Aucune*, dès lors qu'un relevé arrive, s'il est hors de l'étendue, une alerte vous sera envoyée.

Les relevés sont typiquement reçus toutes les 30 minutes, c'est donc là le délais minimum. 

Si vous choisissez un certain nombre d'heures, alors la température doit être hors de l'étendue pendant ce nombre d'heures d'affilé pour que vous receviez une alerte.

### Recevoir plusieurs alertes

Lorsque vous recevez une alerte, la plateforme Meters ne vous en enverra plus d'autres tant que la température ne sera pas revenue dans la plage normale.

Vous recevrez une nouvelle alerte seulement si la température redevient normale, puis sort à nouveau de la plage définie,

> Lorsque vous recevez une alerte, vous devriez vérifier les relevés de la sonde, car la température pourrait avoir encore augmenté depuis que l'alerte a été émise.

> Cette fonctionnalité ne devrait pas être utilisé pour des applications critiques.