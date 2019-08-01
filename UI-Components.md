**eodiro UI Components** is a set of reusable Vue components to be used instead of original HTML tags. It gives you much faster, unified and flexible development experience.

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