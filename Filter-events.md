## Filter with a function

To make the event more specific, there is the option to add a filter function.
When the filter key is provided with a function, this is executed at the moment the AET listener fired.

The result of this filter function (true/false) will indicate if the event should be sent.

```javascript
window._stsp = window._stsp || [];
window._stsp.push({
    'selector':'.searchbox button',
    'event':'Search',
    'filter': function(element, event){
        // only send event when search value isn't empty
        return document.querySelector('.searchbox input[type="search']).value !== '';
    }
});
```

## Filter with document location filters

It's also possible to filter on document.location parameters. 
For instance, if you want the event only to be sent on '.com' and '.nl' environment, you could use the match.hostname filter:

```javascript
window._stsp = window._stsp || [];
window._stsp.push({
    'selector':'h2',
    'event':'header2Click',
    'match': {
        hostname: '\.(nl|com)$'
    }
});
```

Other possible 'match' filters are:
* host
* hostname
* href
* pathname
* protocol
* .. any other document.location attribute
