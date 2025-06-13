This script can be used to add event tracking to a campaign.

### Basic usage

To send a event to sitespect, push a object to _stsp:

```javascript
window._stsp = window._stsp || [];
window._stsp.push({
    'event':'clickOnMainCTA'
});
```

When the event is pushed to _stsp, a request will be made to: `/__ssobj/track?event=clickOnMainCTA`

### Easy click listener

In order to add click tracking to specific elements on the page, you can use the following javascript:
```javascript
window._stsp = window._stsp || [];
window._stsp.push({
    'selector':'button.btn--primary',
    'event':'clickOnMainCTA'
});
```

When the 'selector' property is provided, AET will by default listen for clicks on the element.

### AET attributes


```javascript
{
    'event':'clickOnMainCTA'            // Name for the event to be send to STSP                       * Required
    'selector':'button.btn--primary',   // Selector for the event listener                               Optional
    'callback': (data, event) => {}     // Function to be executed after event has been sent             Optional
    'filter': ($node, event) => {}      // Function that is evaluated before event is sent               Optional
    'form': '#newsletterForm'           // when provided, will add a submit listener to a form           Optional
    'track': 'change'                   // when provided, changes the event listener type                Optional
    'delay': 500                        // when provided, will add a delay of .5s before event is sent   Optional
    'throttle' : 500,                   // when provided, will wait for .5s before sending again         Optional
    'enumerate': true,                  // when provided, will add the index of target element to event  Optional
    'match': {                          // when provided, will filter on document.location object        Optional
         pathname: '/en/contact'
    }
}
```

### Modules
There are a couple of modules to extend the functionality of AET.

* [Element in view](https://github.com/SiteSpect-Europe/Advanced-Event-Tracking/wiki/Module:-element_in_view)
* [Datalayer listener](https://github.com/SiteSpect-Europe/Advanced-Event-Tracking/wiki/Module:-datalayer)
* [Request listener (XHR, fetch and beacons)](https://github.com/SiteSpect-Europe/Advanced-Event-Tracking/wiki/Module:-request-listener)
* [SPA adapter](https://github.com/SiteSpect-Europe/Advanced-Event-Tracking/wiki/Module:-SPA-Adapter)
* [Bubble fix](https://github.com/SiteSpect-Europe/Advanced-Event-Tracking/wiki/Module:-bubble-fix)
* [Media query](https://github.com/SiteSpect-Europe/Advanced-Event-Tracking/wiki/Module:-media-query)

