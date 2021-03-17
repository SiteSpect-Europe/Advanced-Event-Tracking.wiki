This module can be used to make AET instant events work with SPA websites. Whenever there are events with a filter function, or 'match' property defined, these are evaluated every page navigation.

## Example usage
```js
window._stsp.push({
	'event': 'ReachedContactPage',
	'match': {
		'pathName': 'contact'
	}
})
```

## Installation
Make sure [the module code](https://github.com/SiteSpect-Europe/Advanced-Event-Tracking/blob/master/dist/modules/aet.module.spa_adapter.min.js) is loaded after the [AET core js](https://github.com/SiteSpect-Europe/Advanced-Event-Tracking/blob/master/dist/aet.min.js) or make use of the [combined script](https://github.com/SiteSpect-Europe/Advanced-Event-Tracking/blob/master/dist/aet.combined.js) with all modules included.

## Configuration notes
This module monkey patches the History API. Whenever a ```pushState```, ```replaceState```, ```back```, or ```go``` event is detected, all events with 'match' or 'filter' attributes, will be evaluated.