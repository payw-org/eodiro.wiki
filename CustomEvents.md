To develop effeciently, we're providing some useful events(hooks) to use.

## ⚠️ Important Note

Custom events are attached to `document` object. So Unlike Vue's event handling, they are not automatically detached. You should manually remove event listeners when a Vue instance is being destroyed.

## Usage

```js
mounted() {
  document.addEventListener('beforepageleave', callback)
},
beforeDestroy() {
  document.removeEventListener('beforepageleave', callback)
}
```

## Events List

### Page transition

EventName | When
--- | ---
`beforepageleave` | Route change occurs and before page starts to leave.
`afterpageleave` | After current page leaves.
`beforepageenter` | Route change occurs and before destination page starts to enter.
`afterpageenter` | After destination page enters.

### Scroll

EventName | When
--- | ---
`scrollrestored` | After page enters and restores its scroll position. Only available when the route changing direction is backward.
`scrollends` | Scroll reached to bottom of the page.

### Banner

EventName | When
--- | ---
`bannerminified` | The banner enters mini mode.
`bannerspreaded` | The banner spreads to original size.

### Go Back Button

EventName | When
--- | ---
`gobackbtnappeared` | Go back button is appeared.
`gobackbtnhidden` | Go back button is hidden.