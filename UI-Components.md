**eodiro UI Components** is a set of reusable Vue components to be used instead of original HTML tags. It gives you much faster, unified and flexible development experience.

---

- Basic
  - [Button](#button)

- Form
  - [Input](#input)
  - [Textarea](#textarea)

- Layouts
  - [Grid](#grid)

- Blocks
  - [MenuBlock](#menublock)
  - [Accordion](#accordion)

---

## Basic

### Button

> Button's height is `3rem`. So if you wish to add an icon, its height should not exceed the height.

```html
<Button>Click Me</Button>
```
```js
import { Button } from '~/components/ui'

export default {
  components: { Button }
}
```

**Events**
- `@click`

## Form

### Input

```html
<Input v-model="value" />
```
```js
import { Input } from '~/components/ui'

export default {
  components: { Input },
  data() {
    value: ''
  }
}
```

**Bindings**
- `v-model`

**Events**
- `@keydown`
- `@keyup`
- `@keypress`

### Textarea

```html
<Textarea v-model="content" />
```
```js
import { Textarea } from '~/components/ui'

export default {
  components: { Textarea },
  data() {
    content: ''
  }
}
```

**Bindings**
- `v-model`

**Events**
- `@keydown`
- `@keyup`
- `@keypress`


## Layouts

### Grid

This component creates a grid container. Children items will be automatically wrapped down to next lines when they reach the minimum width.

```html
<Grid></Grid>
```
```js
import { Grid } from '~/components/ui

export default {
  components: { Grid }
}
```

**Attributes**

Attribute | Values | Description
--|--|--
`proportion` | `"small" \| "medium" \| "large"` | Decides grid minimum size. Passing nothing equals to "medium".

## Blocks

### MenuBlock

It creates general right-arrowed menu block item.

```html
<MenuBlock></MenuBlock>
```
```js
import { MenuBlock } from '~/components/ui

export default {
  components: { MenuBlock }
}
```

**Slots**
- `icon`: You can add an icon to a block item.
- `content`

**Examples**
```html
<MenuBlock>
  <template v-slot:icon>
    <!-- you should include a classname 'icon' -->
    <span class="icon my-icon"></span>
  </template>

  <template v-slot:content>
    My Block Item
  </template>
</MenuBlock>
```
```scss
.my-icon {
  background-image: '~assets/icon.svg';
}
```

### Accordion

It is a collapsable(foldable) block element.

```html
<Accordion></Accordion>
```
```js
import { Accordion } from '~/components/ui

export default {
  components: { Accordion }
}
```

**Slots**
- `face`
- `content`

**Examples**
```html
<Accordion>
  <template v-slot:face>
    <h3>Always shown</h3>
  </template>

  <template v-slot:content>
    <p>Accordion content</p>
  </template>
</Accordion>
```