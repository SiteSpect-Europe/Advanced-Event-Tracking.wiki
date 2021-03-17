To set up metrics to capture AET events, you need to go to your SiteSpect environment, and click:
[New] -> [Metric]

Name: Any name for the metric

Triggers: 
Change type to: "EventTrack"

As parameter value, use the event name you defined in the _stsp push.

If you want to use the 'capture value' option for a metric, use 'value' as the key for the custom attribute.

```js
window._stsp.push({
    'selector':'.favorites #open',
    'event': 'FavoritesOpened', // < This should be the value you use for the eventTrack metric

    // when using 'value' as key, you can use 'capture value' option in metric setup
    'value': function(){
         return document.querySelector('.favorites .num-fav').innerText
    }
});