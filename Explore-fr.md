La page [Explorer](./Explore-fr) permet aux clients de visionner, télécharger et ajouter des signets pour les données.

[![Capture de la page Explorer](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/explore.png)](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/explore.png)

> Lorsque vous changez les paramètres de cette page, son URL est mise à jour. Cela signifie que vous pouvez recharger cette page, ou la sauvegarder dans les signets de votre navigateur, et vous serez présenté avec le même graphique la prochaine fois.

## Graphique

Sur ordinateur, vous pouvez survoler le graphique afin d'afficher des détails quant aux données.

Sur mobile, vous pouvez toucher et garder appuyé pour révéler la même info-bulle.

Sur mobile, l'info-bulle disparaît dès que vous relâchez l’appuie.

Mais si vous effectuez une tape rapide, l'info-bulle restera visible jusqu'à ce que vous tapiez ailleurs dans la page.

[![Capture de l'info-bulle du graphique](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/explore-tooltip.png)](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/explore-tooltip.png)

## Télécharger

En cliquant sur la flèche vers le bas bleue à droite de l'écran, vous pouvez ouvrir la popup *Télécharger*.

[![Capture de la popup Télécharger](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/explore-download.png)](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/explore-download.png)

Vous pouvez sélectionner l'un des formats suivants :

- [CSV](https://fr.wikipedia.org/wiki/Comma-separated_values): peut être importé dans les tableurs comme Microsoft Excel
- [JSON](https://fr.wikipedia.org/wiki/JSON): peut continué à être analysé avec un langage de programmation

Cette popup peut être fermée en cliquant sur *Annuler*, en cliquant sur l'arrière-plan noirci, ou en pressant la touche *ESC*.

## Signet

En cliquant sur l'icône de signet bleue à droite de l'écran, vous pouvez ouvrir la popup *Signet*.

[![Capture de la popup Signet](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/explore-bookmark.png)](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/explore-bookmark.png)

Ajouter un signet va ajouter le graphique actuellement configuré à votre tableau de bord, visible sur la page [Index](./Index).

Vous pouvez choisir un nom personnalisé si vous le souhaitez. Le nom par défaut inclu la description de la première ressource, ainsi que la période choisie.

> Veuillez noter que la période reste relative. Exemple :
> 
> Le *27 Août* vous ajoutez un signet pour un graphique affichant la période *Il y a 2 jours*, qui équivaut actuellement au *25 Août*.
> 
> Le jour suivant, ce graphique n'affichera plus le *25 Août*. Il affichera le *26 Août*.

Cette popup peut être fermée en cliquant sur *Annuler*, en cliquant sur l'arrière-plan noirci, ou en pressant la touche *ESC*.

## Sélectionner des ressources

En sélectionnant le champ texte précédé d'une icône de recherche, un menu déroulant à choix multiple apparaît.

[![Capture du menu déroulant à choix multiple](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/explore-select.png)](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/explore-select.png)

### Recherche

En écrivant dans la champ texte, vous recherchez des ressources.

> Par exemple, vous pouvez taper le nom de l'un de vos sites, "Atelier", pour voir toutes les ressources de ce site.
> 
> Ou alors le type d'une ressource, "Eau", afin de voir toutes les ressources de ce type.

Lorsque vous avez tapé quelque chose, une icône de retour en arrière apparaît à droite du champ texte. Si vous cliquez sur cette icône, le champ texte sera vidé.

> Veuillez noter que sur mobile, cliquer sur le champ texte ouvrira votre clavier.
> 
> Si ensuite vous ne tapez rien mais sélectionnez une entrée parmi les résultats, le clavier se fermera immédiatement, ce qui peut être frustrant.
> 
> Le clavier restera fermé jusqu'à ce que vous cliquiez à nouveau sur le champ texte.

### Tout sélectionner / désélectionner

Le bouton en haut du menu déroulant bascule la sélection de tous les **résultats de la recherche**.

Si un quelconque résultat est sélectionné, le bouton proposera de tout désélectionner. Sinon, il proposera de tous sélectionner.

> Afin de vider le graphique pour recommencer, vous devriez vider le champ de recherche afin de révéler toutes les ressources, puis cliquer sur *Tout désélectionner*.

### Sélectionner / Désélectionner un seul

Afin de sélectionner ou désélectionner l'un des résultats de la recherche, vous pouvez le cliquer. La checkbox à sa gauche sera active lorsque la ressource est affichée sur le graphique.

### Fermer

Pour fermer le menu déroulant à choix multiple, vous pouvez soit cliquer n'importe ou d'autre dans la page, ou utiliser l'icône de croix en haut à droite du menu déroulant.

## Agrégat

Par défaut, les données sont regroupées ("agrégées") par heure.

Si vous souhaitez afficher un mois entier, vous pourriez vouloir voir vos données non pas par heure, mais peut-être par jour, ou par semaine.

Le menu déroulant *Agrégat* sert à cela.

> Veuillez noter que si vous affichez un jour et agrégez par jour, un seul point sera généré sur le graphique.
> 
> Ceci peut être utile afin de voir le total du jour.

## Afficher

Par défaut, le graphique affiche un seul jour.

Le menu déroulant *Afficher* vous permet de choisir quel type de période vous souhaitez afficher à la fois.

## Décalage

[![Capture du contrôle de décalage](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/explore-offset.png)](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/explore-offset.png)

Par défaut, la dernière période est affichée. Cela peut être "Aujourd'hui", "Cette semaine", etc.

Vous pouvez parcourir les périodes en utilisant les boutons gauche et droit.

La période actuellement sélectionnée est écrite en Français à gauche des contrôles.

Si vous souhaitez revenir à la période actuelle en un clic, vous pouvez utiliser le bouton double flèche droite.