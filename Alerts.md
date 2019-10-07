The [Alerts](./Alerts) page allows clients to view, edit, add and delete alerts.

[![Screenshot of the Alerts page](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/alerts.png)](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/alerts.png)

> On a new account, you won't have any alerts.

## Edit alert

To edit an alert, click anywhere from it's name to the edit icon on the right.

An *edit* popup will appear. The options are described below, as it is the same popup as the *create* popup.

## Delete alert

To permanently delete an alert, click on its trash icon on the right.

You will be asked to confirm the deletion by clicking again on the trash that turned red.

[![Screenshot of the deletion confirmation](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/alerts-delete.png)](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/alerts-delete.png)

Clicking anywhere else on the page will cancel the deletion, and the trash icon will return to normal.

## New alert

Clicking on the *New alert* button will open a popup. The popup's options are described below.

## Popup options

[![Screenshot of the Objectives popup](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/alerts-popup.png)](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/alerts-popup.png)

The popup can be closed by clicking on *Cancel*, clicking on the darkened background, or pressing the *ESC* key.

### Temperature sensor

Clicking on the *Search for a resource* text field will open a drop-down. By typing in the field, you can search for a specific resource.

> Note that only the *Temperature* resources are included in this drop-down.

To select a resource, click on it. The content of the text field will be replaced by the name of the resource.

Once you typed something, a backspace icon will appear at the right of the text field. If you click that icon, the text field will be emptied.


[![Screenshot of the search control](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/alerts-popup-search.png)](https://raw.githubusercontent.com/winktim/meters.ch/master/wiki/en/alerts-popup-search.png)

> A resource is required to create an alert. The *Confirm* button will be grayed out until you choose a resource

### Expected temperatures

You can set the range of temperatures that are expected from the sensor.

Theses values are inclusive. If you set the minimum to 14°C, then 14°C is considered normal.

### Tolerance

The tolerance defined for how long the sensor should read values outside the given expected range before the alert is sent.

This is useful if you only consider the temperatures to be a problem for an extended period of time, or if it fluctuates a lot.

The tolerance can either be:

- None
- For: a given amount of hours

If you choose *None*, then as soon as a new reading comes in, if it is outside the range, you will be sent an alert.

The readings are typically received every 30 minutes, so that is the minimum delay.

If you choose a given amount of hours, then the temperature has to be outside the given range for that amount of hours straight for you to receive an alert.

### Receiving multiple alerts

Once you received an alert, the Meters platform will not give you any other alerts as long as the temperature has not gone back to normal.

Only if the temperature goes back to normal, then goes outside the given range again will you receive a new alert.

> If you receive an alert, you should check the sensor's readings, as the temperature might have gotten even higher after the alert was triggered.

> This feature should not be used for mission-critical applications.