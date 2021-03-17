Sometimes events won't bubble up the document. Since AET listens at document level, this can result in AET not detecting events. To resolve this, you can use the bubble fix module.

To use the module, define the attribute ```bubble-fix``` and set it to ```true``` 

You can use it for the regular click events, but also for any other event like submit, keyup, mouseenter, etc.

## Example usage
```js
window._stsp.push({
	'event': "Search",
	"bubble-fix": true, // enable the module
	"track": "submit",
	'selector': "#search-form",
	'callback': function(){
		console.log('form submit captured!', arguments)
	},
	'query': function($form){
		return $form.querySelector('input.query').value
	}
})
```

## Installation
Make sure [the module code](https://github.com/SiteSpect-Europe/Advanced-Event-Tracking/blob/master/dist/modules/aet.module.bubble_fix.min.js) is loaded after the [AET core js](https://github.com/SiteSpect-Europe/Advanced-Event-Tracking/blob/master/dist/aet.min.js) or make use of the [combined script](https://github.com/SiteSpect-Europe/Advanced-Event-Tracking/blob/master/dist/aet.combined.js) with all modules included.

## Configuration notes
This module will only activate if there are events that require the bubble fix. Whenever the module is active, it will add a mutationObserver to the document, waiting for the elements to appear in the DOM. Whenever it is found, the eventListener is placed on the element.