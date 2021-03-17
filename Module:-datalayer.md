With the datalayer module, it's possible to send events whenever some event is added to the datalayer.

This module will monkeypatch the datalayer object. Any time an event is added, the event will be evaluated.<br>
You can define any part of the event as the trigger to send the event.

## Example usage
```js
window._stsp.push({
	'event': "DataLayer event",
	'selector': true, // < required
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
Make sure [the module code](https://github.com/SiteSpect-Europe/Advanced-Event-Tracking/blob/master/dist/modules/aet.module.datalayer.min.js) is loaded after the [AET core js](https://github.com/SiteSpect-Europe/Advanced-Event-Tracking/blob/master/dist/aet.min.js) or make use of the [combined script](https://github.com/SiteSpect-Europe/Advanced-Event-Tracking/blob/master/dist/aet.combined.js) with all modules included.

## Configuration notes
Since the datalayer can be bound to different names (eg. dataLayer, DataLayer, etc.), you can define the correct variable to use.<br>
In the start of the module, the following variable defines the datalayer name:
```
window.SS.Tracking.aet_dl_key="datalayer"
```