**eodiro UI Components** is a set of reusable components to give you much faster, unified and flexible development experience.

> **_NOTE:_** You must use these UI components instead of raw HTML tags.

- [EodiroButton](#eodirobutton)

## EodiroButton

### Migrating
Replace HTML `<button></button>` with `<eodiro-button></eodiro-button>`.

### Example
```html
<template>
  <eodiro-button @click=""></eodiro-button>
</template>
```
```js
import { EodiroButton } from '~/components/ui'

export default {
  components: { EodiroButton }
}
```

### Events
- `@click`