With the datalayer module, it's possible to send events whenever some event is added to the datalayer.

This module will monkeypatch the datalayer object. Any time an event is added, the event will be evaluated.
You can define any part of the event as the trigger to send the event.

## Example usage
```
_stsp.push({
	'event': "DataLayer event",
	'selector': true,
	'track': "datalayer",
	'filter': function($node, item){
		try {
			return item.eventCategory === 'banners' && item.eventValue.indexOf('CTA 3') > -1
		} catch (error) {}
		return false;
	}
})
```

## Installation
Make sure [the module code](https://github.com/SiteSpect-Europe/Advanced-Event-Tracking/blob/master/dist/modules/aet.module.datalayer.min.js) is loaded after the AET core js.

## Configuration notes
Since the datalayer can be bound to different names (eg. dataLayer, DataLayer, etc.), you can define the correct variable to use.<br>
In the start of the module, the following variable defines the datalayer name:
```
window.SS.Tracking.aet_dl_key="datalayer"
```