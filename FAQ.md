## Event did not fire

If the event did not fire, it could have multiple causes. 
### Selector is incorrect
It might be that the selector is incorrect. If you test the selector in the console, does it find it?
```document.querySelector('[someElement]"]')```
### Is AET loaded?
This can be checked by validating if ```window.SS.Tracking``` is defined and has methods.

### Event bubbling
All event handlers are put on the document. If a component has called event.preventPropognation, and stopped the event from bubbling up the DOM, AET won't be able to detect it.

#### Event bubble-fix module
With the [bubble fix module](https://github.com/SiteSpect-Europe/Advanced-Event-Tracking/wiki/Module:-bubble-fix) you can define the 'bubble-fix' attribute, that will resolve this issue. This will also account for elements that are not in the DOM when the event is added.

#### Manual fix
To fix this manually, set an event listener on the element, and use the following push to send a metric manually:
```js
window._stsp.push({
    'event': 'SomeEventToBeSent'
});
```



