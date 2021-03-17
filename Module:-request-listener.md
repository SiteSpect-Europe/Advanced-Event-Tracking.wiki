With the request listener module, it's possible to send events whenever some request is made by the browser.

You can use the ```url_match``` attribute to define the URL condition. This can be either a string or a regex. 

## Example usage
```js
window._stsp.push({
	event: "GALoaded",
	url_match: "google-analytics.com/analytics.js",
	track: 'request'
})

window._stsp.push({
	event: "ProductQuickPreview",
	url_match: /api\/.*-quickpreview/,
	track: 'request',
	callback: function(event, prom){
		console.log('fetch callback', arguments)
		if(prom){
			prom.json().then(res => console.log('got JSON body in callback!', res))
		}
	}
})
```

## Installation
Make sure [the module code](https://github.com/SiteSpect-Europe/Advanced-Event-Tracking/blob/master/dist/modules/aet.module.request_listener.min.js) is loaded after the [AET core js](https://github.com/SiteSpect-Europe/Advanced-Event-Tracking/blob/master/dist/aet.min.js) or make use of the [combined script](https://github.com/SiteSpect-Europe/Advanced-Event-Tracking/blob/master/dist/aet.combined.js) with all modules included.

## Configuration notes
This module monkey patches the XHR, Fetch, and beacon API. For Fetch requests, there is a second argument in the callback where a clone of the promise is provided. This clone can be used the respond based on the content of the request. For XHR and beacon requests the response content is not available.