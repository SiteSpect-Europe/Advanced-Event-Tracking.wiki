When an event is sent, the callback function is called. With this you can, for instance, also send the event to GA.

```js
_stsp.push({
    'selector':'#mainCta',
    'event':'CtaClicked',
    'callback': function(data){
         /**
          * data =
          * {
          *      event: 'CtaClicked'
          * }
          * 
          * Data = the AET event object, with the custom attributes included, methods / functional keys excluded
          **/
         datalayer.push(data)
    }
});
```