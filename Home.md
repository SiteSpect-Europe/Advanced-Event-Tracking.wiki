## Flexible & Advanced Event Tracking for SiteSpect

This script can be used to add event tracking to a campaign.

### Basic usage

In order to add click tracking to specific elements on the page, you can use the following javascript:
```javascript
var _stsp = _stsp || [];
_stsp.push({
    'selector':'button.btn--primary',
    'event':'clickOnMainCTA'
});
```

When the element is clicked, a request will be made to: `/__ssobj/track?event=clickOnMainCTA`