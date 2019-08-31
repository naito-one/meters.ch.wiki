The [Explore](https://github.com/winktim/meters.ch/wiki/Explore) page allows clients to view, download and bookmark their data.

[![Screenshot of the Explore page](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/explore.png)](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/explore.png)

> While changing the parameters on this page, the URL of the website will be modified. That means you can reload the page, or save it in your browser's bookmarks and you will be presented with the exact same chart next time.

## Chart

On desktop, you can hover over the chart to view detailed information about the data.

On mobile, you can touch and hold to reveal the same tooltip.

On mobile, the tooltip will disapear as soon as you stop holding down the touch.

If you do a quick tap however, the tooltip will stay visible until you tap somewhere else.

[![Screenshot of the chart's tooltip](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/explore-tooltip.png)](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/explore-tooltip.png)

## Download

By clicking on the blue down arrow icon on the right, you can open the *Download* popup.

[![Screenshot of the Download popup](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/explore-download.png)](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/explore-download.png)

You can select one of the following formats:

- [CSV](https://en.wikipedia.org/wiki/Comma-separated_values): can be imported into Microsoft Excel and other table software
- [JSON](https://en.wikipedia.org/wiki/JSON): can be processed further with any programming language

The popup can be closed by clicking on *Cancel*, clicking on the darkened background, or pressing the *ESC* key.

## Bookmark

By clicking on the blue bookmark icon no the right, you can open the *Bookmark* popup.

[![Screenshot of the Bookmark popup](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/explore-bookmark.png)](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/explore-bookmark.png)

Adding a bookmark will add the currently configured chart to the Dashboard, visible on the [Index](https://github.com/winktim/meters.ch/wiki/Index).

You can give the chart a custom name if you want. The default name includes the description of the first resource and the period chosen.

> Note that the period stays relative. Example:
> 
> On the *27th of August* you bookmark a chart showing the *2 days ago* period, which currently is the *25th of August*
> 
> The next day, that chart will not show the *25th of August* anymore. It will show the *26th of August*.

The popup can be closed by clicking on *Cancel*, clicking on the darkened background, or pressing the *ESC* key.

## Select resources

By selecting the text field preceded by a search icon, a multi-select drop-up will appear.

[![Screenshot of the Bookmark popup](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/explore-select.png)](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/explore-select.png)

### Search

By typing in the text field, you can search for resources.

> For example, you can type the name of one of your sites "Atelier" to see all resources of that site
> 
> Or the type of a resource "Water" to see all resources of that type.

Once you typed something in the search field, a backspace icon will appear at the right of the text field.

If you click that icon, the search field will be emptied.

> Please note that on mobile, clicking on the text field will open your keyboard.
> 
> If you do not type anything in and instead select one of the results, the keyboard will immediately close, which can be annoying.
> 
> The keyboard will stay closed until you click in the text field again.

### Select / Deselect all

The button at the top of the drop-up toggles the selection of all the **search results**.

If any search result is selected, the button will prompt to deselect all search results. Otherwise, it will prompt to select them all.

> To empty the chart and start over, you would clear the search field to reveal all your resources, then click on *Deselect all*

### Select / Deselect one

To select or deselect one of the search results, you can click on it. The checkbox on it's left will be checked if the resource is currently shown on the chart.

### Close

To close the multi-select drop-up, you can either click anywhere else on the page, or use the *cross icon* at the top right of the drop-up.


## Aggregate

By default, your data is regrouped ("aggregated") by hour.

If you want to display a full month, you might not want to see your data by hour, but maybe by day, or week.

The *Aggregate* drop-down let's you choose just that.

> Note that if you show a day and aggregate the data by day, a single data point will be generated.
> 
> This can be useful if you want to know the total value for that day.

## Show

By default, the chart displays a single day.

The *Show* drop-down let's you choose what kind of period you want to display at once.

## Offset

[![Screenshot of the Offset control popup](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/explore-offset.png)](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/explore-offset.png)

By default, the last period is shown. That can be "Today", "This week", etc.

You can cycle through the periods by using the left and right buttons.

The currently selected period is written in plain English on the left of the controls.

If you want to come back to the current period in one go, you can click the double right arrow button.