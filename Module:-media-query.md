With the request media query module, it's possible to send events whenever some CSS media query is matching.

You can use the ```responsive_query``` attribute to define the media query condition.

Make sure to use ```track: 'media-query'``` to enable the module

[Using CSS media querys](https://www.w3schools.com/css/css_rwd_mediaqueries.asp)

## Example usage
```js
window._stsp = window._stsp || [];

window._stsp.push({
	event: "MobileResolution",
	responsive_query: "(max-width: 500px)",
	track: 'media-query'
})

window._stsp.push({
	event: "TabletResolution",
	responsive_query: "(min-width: 500px) and (max-width: 1000px)",
	track: 'media-query'
})

window._stsp.push({
	event: "DesktopResolution",
	responsive_query: "(min-width: 1000px)",
	track: 'media-query',
	callback: function(event, responsiveEvent){
		// callback of event
	}
})
```

## Installation
Make sure [the module code](https://github.com/SiteSpect-Europe/Advanced-Event-Tracking/blob/master/dist/modules/aet.module.media_query.min.js) is loaded after the [AET core js](https://github.com/SiteSpect-Europe/Advanced-Event-Tracking/blob/master/dist/aet.min.js) or make use of the [combined script](https://github.com/SiteSpect-Europe/Advanced-Event-Tracking/blob/master/dist/aet.combined.js) with all modules included.