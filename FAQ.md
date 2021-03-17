## Event bubbling
All event handlers are put on the document. If a component has called event.preventPropognation, and stopped the event from bubbling up the DOM, AET won't be able to detect it.

To fix this, set a manual event listener on the element, and use the following push to send a metric manually:
```js
window._stsp.push({
    'event': 'SomeEventToBeSent'
});
```

## Event did not fire

If the event did not fire, it could have multiple causes. 
* Selector is incorrect
* Event did not bubble up
* AET not loaded?

