**eodiro UI Components** is a set of reusable Vue components to be used instead of original HTML tags. It gives you much faster, unified and flexible development experience.

---

- Interactions
  - [EodiroButton](#eodirobutton)
  - [EodiroInput](#eodiroinput)
  - [EodiroTextarea](#eodirotextarea)

- Blocks
  - [EodiroBlockContainer](#eodiroblockcontainer)
  - [EodiroBlockItem](#eodiroblockitem)

---

# Interactions

## EodiroButton

> EodiroButton's height is `3rem`. So if you wish to add an icon, its height should not exceed the height.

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

# Blocks

## EodiroBlockContainer

This component creates a grid container for multiple `EodiroBlockItem`.

```html
<eodiro-block-container>
  <eodiro-block-item></eodiro-block-item>
</eodiro-block-container>
```
```js
import {
  EodiroBlockContainer,
  EodiroBlockItem
} from '~/components/ui/block/EodiroBlockContainer.vue

export default {
  components: { EodiroBlockContainer, EodiroBlockItem }
}
```

## EodiroBlockItem

Use it with `EodiroBlockContainer`.

```html
<eodiro-block-container>
  <eodiro-block-item></eodiro-block-item>
</eodiro-block-container>
```
```js
import {
  EodiroBlockContainer,
  EodiroBlockItem
} from '~/components/ui/block/EodiroBlockContainer.vue

export default {
  components: { EodiroBlockContainer, EodiroBlockItem }
}
```

### Slots
- `icon`: You can add an icon to a block item.
- `content`

**Examples**
```html
<eodiro-block-item>
  <template v-slot:icon>
    <!-- you should include a classname 'icon' -->
    <span class="icon my-icon"></span>
  </template>

  <template v-slot:content>
    My Block Item
  </template>
</eodiro-block-item>
```
```scss
.my-icon {
  background-image: '~assets/icon.svg';
}
```

