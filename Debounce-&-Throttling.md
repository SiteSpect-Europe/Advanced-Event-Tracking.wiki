## Event Debouncing & Throttling

To prevent rapid, repeated firing of tracking requests (such as during fast user input, continuous typing, or scrolling), you can enable event debouncing or throttling.

Setting the `debounce` key specifies an idle delay in milliseconds. When an event triggers, the tracking framework waits for the configured timeout before sending the request. If a matching event occurs during this waiting period, the prior request is cancelled and the timer resets to the full duration. Only the final event payload is transmitted once activity ceases.

Setting the `throttle` key specifies a lockout window in milliseconds. When an event triggers, the tracking framework sends the request immediately and starts the timer. If matching events occur during this active window, they are ignored and dropped. Once the timer expires, the next incoming event will send immediately and restart the lock.



### Basic Example

```javascript
window._stsp = window._stsp || [];
window._stsp.push({
    'event': 'key_pressed',
    'debounce': 1000 // Waits 1000ms after the last keypress before sending
});

window._stsp.push({
    'event': 'key_pressed',
    'throttle': 1000 // Send and then block similar events for 1000ms
});



