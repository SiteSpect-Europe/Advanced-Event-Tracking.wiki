To track forms, or elements within a form, AET has some options:

## Track form submissions
To track a form submission, add the following:

```javascript
window._stsp = window._stsp || [];
window._stsp.push({
    'event': 'FormSubmitted',
    'form':'form#newsletterForm'
});
```

Results in: `/__ssobj/track?event=FormSubmitted`

This will only work if there is an actual submit event triggered on the form. 

## Track manually

When there is no submit event, you can target the submit button of the form.
In some cases you will need to evaluate if there have been any errors, this can be done by the filter function.
When using this setup, it's recommended to add a delay for the origins site script to update the DOM.


```javascript
window._stsp = window._stsp || [];
window._stsp.push({
    'event': 'FormSubmitted',                   // name of the event
    'selector':'#newsletterForm button#submit', // target selector for listener

    // no errors elements in form?
    'filter': function($node, event){
        return document.querySelectorAll('#newsletterForm .has-error').length === 0
    },

    // give the site some time to update the DOM with possible errors after clicking the target
    'delay': 250
});
```

Results in: `/__ssobj/track?event=FormSubmitted`

## Track form submissions with element values
To track a form submission with element values, add the following:

```javascript
window._stsp = window._stsp || [];
window._stsp.push({
    'event': 'FormSubmitted',
    'form':'form#newsletterForm',
    'customer-type': function($formNode, event){
        return $formNode.querySelector('input.c-type').value
    }
});
```

Results in: `/__ssobj/track?event=FormSubmitted&customer-type=B2C`

## Tracking select boxes
To track select boxes, you can use AET to listen for specific events.

Send an event when select boxes change value:
```javascript
window._stsp = window._stsp || [];
window._stsp.push({
    'selector':'#filters select.sort-order',
    'event':'SortOrderChanged',
    'type':'change'
});
```

Results in: `/__ssobj/track?event=SortOrderChanged&value=price-desc`

In this case, because of the 'type: change' AET will add the value of the target element to the event.



