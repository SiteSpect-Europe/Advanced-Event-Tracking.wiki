To easily add the index number of the target when sending the event, you can add the attribute 'enumerate' to the AET event object. This expects a boolean, and when true, will add the index of the current element compared to the selector to the request.

Lets say you have multiple banners in the sidebar, when setting up the AET Object as follows:
```js
window._stsp.push({
    'selector':'.sidebar .banner',
    'event':'BannerClicked',
    'enumerate': true
});
```

When the element is clicked, a request will be made to: 

`/__ssobj/track?event=BannerClicked&sequence=1`

Where 'sequence=XX' will hold the index number of the clicked banner. So the first banner click will have sequence=1, second one 2, etc.