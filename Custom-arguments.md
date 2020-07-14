To add custom arguments to an AET event, just add more attributes. 

```javascript
var _stsp = _stsp || [];
_stsp.push({
    'selector':'h2',
    'event':'header2Click',
    'some-attribute': 'some-value',
    'another-attribute': 'another-value',
});
```

When the element is clicked, a request will be made to: `/__ssobj/track?event=header2Click&some-attribute=some-value&another-attribute=another-value`

## Reserved attributes
Some attributes are used for the functionality of AET, and cannot be used as custom attributes:
* selector
* event
* enumerate
* match
* filter
* callback
* form

