With the element_in_view module, it's possible to send events whenever some element is within the viewport.

```
_stsp.push({
	'event': "SaleBannerVisible",
	'selector': "#banner-313",
	'persistent': true,
	'track': "element_in_view",
	'callback': function(){
		console.log('Title seen, event has been sent!', arguments)
	}
})
```

To use the module, add the module script code after the AET code. 
Module script:
https://github.com/SiteSpect-Europe/Advanced-Event-Tracking/blob/master/dist/tracking.module.element_in_view.min.js