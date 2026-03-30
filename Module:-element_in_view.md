With the element_in_view module, it's possible to send events whenever some element is visible within the viewport.

When providing the "persistent" attribute, the document will keep tracking the banner even when it has been visible. This could be used to track how many times a specific element has been in the view. 

## Example usage
```js
window._stsp.push({
	'event': "SaleBannerVisible",
	'selector': "#banner-313",
	'persistent': true,
	'track': "element_in_view",
        'threshold' : .5, // 50% in view
	'callback': function(data){
		console.log('Title seen, event has been sent!', data)
	}
})
```

## Installation
Make sure [the module code](https://github.com/SiteSpect-Europe/Advanced-Event-Tracking/blob/master/dist/modules/aet.module.element_in_view.min.js) is loaded after the [AET core js](https://github.com/SiteSpect-Europe/Advanced-Event-Tracking/blob/master/dist/aet.min.js) or make use of the [combined script](https://github.com/SiteSpect-Europe/Advanced-Event-Tracking/blob/master/dist/aet.combined.js) with all modules included.

## Configuration notes
To improve performance, this module will use a throttled scroll & resize event listener, by default it is throttled at 1 execution every 100ms. You can manually update the ```throttleSpeed``` variable in the module code when deployed if wanted.<br>