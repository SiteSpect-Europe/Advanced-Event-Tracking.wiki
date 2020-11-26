If you want to listen to another event then 'click', you can define the event type in the 'track' property.

For instance, you want to send an event when a user started typing in an input field

```javascript
var _stsp = _stsp || [];
var hasUsedSearchBox = false;
_stsp.push({
    'selector': '.searchbox input',
    'event': 'SearchboxTyped',
    'track': 'keyup',
    'filter': function($node, event){
        return hasUsedSearchBox === false
    },
    'callback': function(data, event){
         hasUsedSearchBox = true
    },
});
```

By adding a filter and callback function, we can prevent the event from firing every time the listener hits.

