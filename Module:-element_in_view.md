With the element_in_view module, it's possible to send events whenever some element is within the viewport.

Once the element is within the viewport, it will evaluate the other properties like filter, match, etc

When providing the "persistent" attribute, the document will keep tracking the banner even when it has been visible. This could be used to track how many times a specific element has been in the view. 

```
_stsp.push({
	'event': "SaleBannerVisible",
	'selector': "#banner-313",
	'persistent': true,
	'track': "element_in_view",
	'callback': function(data){
		console.log('Title seen, event has been sent!', data)
	}
})
```

To use the module, add the module script code after the AET code. 

Module script:
https://github.com/SiteSpect-Europe/Advanced-Event-Tracking/blob/master/dist/modules/aet.module.element_in_view.min.js