To add custom arguments to an AET event, just add more attributes. 
Any custom attribute can be a function, where the return value will be used for the request.

```javascript
window._stsp = window._stsp || [];
window._stsp.push({
    'selector':'h2',
    'event':'header2Click',
    'some-attribute': 'some-value',
    'header-title': function($node, event){
         return $node.innerText
    },
});
```

When the element is clicked, a request will be made to: 

`/__ssobj/track?event=header2Click&some-attribute=some-value&header-title=Contact us`


## Reserved attributes
Some attributes are used for the functionality of AET, and cannot be used as custom attributes:
* selector
* event
* enumerate
* match
* filter
* callback
* form
* delay