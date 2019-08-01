**eodiro UI Components** is a set of reusable Vue components to be used instead of original HTML tags. It gives you much faster, unified and flexible development experience.

---

- Interactions
  - [EodiroButton](#eodirobutton)
  - [EodiroInput](#eodiroinput)
  - [EodiroTextarea](#eodirotextarea)

- Box
  - EodiroBoxContainer
  - EodiroBoxItem

---

## EodiroButton

```html
<template>
  <eodiro-button>Click Me</eodiro-button>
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

---

## EodiroInput

```html
<template>
  <eodiro-input v-model="value" />
</template>
```
```js
import { EodiroInput } from '~/components/ui'

export default {
  components: { EodiroInput },
  data() {
    value: ''
  }
}
```

### Events
- `@keydown`
- `@keyup`
- `@keypress`

---

## EodiroTextarea

```html
<template>
  <eodiro-textarea v-model="content" />
</template>
```
```js
import { EodiroTextarea } from '~/components/ui'

export default {
  components: { EodiroTextarea },
  data() {
    content: ''
  }
}
```

### Events
- `@keydown`
- `@keyup`
- `@keypress`