To develop effeciently, we're providing some useful events(hooks) to use.

## Usage

```js
document.addEventListener('beforepageleave', (e) => {
  // Do something here
})
```

## Events List

EventName | When
--- | ---
`beforepageleave` | Route change occurs and before page starts to leave.
`afterpageleave` | After current page leaves.
`beforepageenter` | Route change occurs and before destination page starts to enter.
`afterpageenter` | After destination page enters.
`scrollrestored` | After page enters and restores its scroll position. Only available when the route changing direction is backward.