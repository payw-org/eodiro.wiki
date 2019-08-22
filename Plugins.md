## eodiro Dialog

It replaces browser's default `window.alert`and `window.confirm`.

### Usage

```js
import Dialog from '~/plugins/eodiro-dialog'

new Dialog().alert('Alert')

new Dialog().confirm('Do you confirm?')
  .then((response) => {
    // Asynchronous
    if (response.data) {
      // User confirms
    } else {
      // User declines
    }
  }).catch((error) => {
    // Error handling
    console.error(error)
  })
```