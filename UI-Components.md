**eodiro UI Components** is a set of reusable Vue components to be used instead of original HTML tags. It gives you much faster, unified and flexible development experience.

- [EodiroButton](#eodirobutton)

## EodiroButton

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


## EodiroInput

```html
<template>
  <eodiro-input />
</template>
```
```js
import { EodiroInput } from '~/components/ui'

export default {
  components: { EodiroInput }
}
```

### Events
- `@input`
- `@keydown`
- `@keyup`
- `@keypress`


## EodiroTextarea

```html
<template>
  <eodiro-textarea></eodiro-textarea>
</template>
```
```js
import { EodiroTextarea } from '~/components/ui'

export default {
  components: { EodiroTextarea }
}
```

### Events
- `@input`
- `@keydown`
- `@keyup`
- `@keypress`