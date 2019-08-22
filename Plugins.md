## eodiro Dialog

It replaces browser's default `window.alert`and `window.confirm`.

### Usage

```js
import Dialog from '~/plugins/eodiro-dialog'

new Dialog().alert('Alert')

new Dialog().confirm('Do you confirm?')
  .then((choice) => {
    // Asynchronous
    if (choice) {
      // User confirms
    } else {
      // User declines
    }
  })

// Using async/await
async funcName () {
  const choice = await new Dialog().confirm('Do you confirm?')
  // Do something
}
```