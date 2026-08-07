## Event Debouncing

To prevent rapid, repeated firing of tracking requests (such as during fast user input, continuous typing, or scrolling), you can enable event debouncing.

Setting the `debounce` key specifies an idle delay in milliseconds. When an event triggers, the tracking framework waits for the configured timeout before sending the request. If a matching event occurs during this waiting period, the prior request is cancelled and the timer resets to the full duration. Only the final event payload is transmitted once activity ceases.

### Basic Example

```javascript
window._stsp = window._stsp || [];
window._stsp.push({
    'event': 'key_pressed',
    'debounce': 1000 // Waits 1000ms after the last keypress before sending
});

