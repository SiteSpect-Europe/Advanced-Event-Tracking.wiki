When an event is sent, the callback function is called. With this you can, for instance, also send the event to GA.

```js
_stsp.push({
    'selector':'#mainCta',
    'event':'CtaClicked',
    'callback': function(data, event){
         /**
          * data =
          * {
          *      event: 'CtaClicked'
          * }
          * 
          * Data = the AET event object, with the custom attributes included, methods / functional keys excluded
          * 
          * event = Original click event, or other event when using the 'track' property
          * 
          **/
         datalayer.push(data)
    }
});
```