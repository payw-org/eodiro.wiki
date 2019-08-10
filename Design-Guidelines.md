## Layouts

### default.vue

Nuxt.js has a notion of **_layouts_**. You can just consider it as an `App.vue` file on a traditional Vue app.

![iPhone SE](https://user-images.githubusercontent.com/19797697/62354100-115b1c80-b547-11e9-9978-5b2059f9c9f7.png)

Padding, margin, width, max-width and all other style attributes are already defined, so you don't have to think about them when you develop new pages. You can customize them by styling the root element of a component.


## Responsive Design
Only use `rem` when you define a size. The `rem`ed size will automatically change based on devices' viewport width.

## Typography
### Headings
Use `h1 ~ h3` when you create titles or headings. Don't use `h4 ~ h6`. It also means that you should not make any circumstance that requires `h4 ~ h6`.

> **_NOTE:_** Do not use them just to make text bold or big. Use other tags for that.

### Paragraph
You can simply use `p` tags to create paragraphs.

## Colors
### Variables
Use `#fff` and `#000` for white and black. Don't use `white` or `black` directly on any color property.

**Basic**

name | value | description
--|--|--
`$base-white` | `#f8f8f8` | Softly dimmed white color for texts.
`$base-white-blue` | `#f5f6f8` | Slightly bluish white color for elements fill.
`$base-black` | `#222` | Softly dimmed black color for texts.
`$base-black-soft` | `#1f1f1f` | Black color for elements fill.
`$base-gray` | `#949494` | Gray color that looks great on both light mode and dark mode.

**Chroma**

name | value | description
--|--|--
`$c-step--4` | `#ff3852` | This is a primary color across the entire system.

**Translucent**

Use these colors to make distinctive area on another elements.

name | value | description
--|--|--
`$t-white` | `rgba(#fff, 0.05)` | Translucent white for light mode.
`$t-black` | `rgba(#000, 0.05)` | Translucent black for dark mode.

### Background Colors
mixin | default | dark mode
--|--|--
`@mixin bg` | `#fff` | `#000`
`@mixin bg-inverted` | `#000` | `#fff`
`@mixin elm-fill` | `$base-white-blue` | `$base-black-soft`
`@mixin elm-fill-inverted` | `$base-black-soft` | `$base-white-blue`

### Text Colors
mixin | default | dark mode
--|--|--
`@mixin text-color` | `$base-black` | `$base-white`
`@mixin text-color-inverted` | `$base-white` | `$base-black`

### Dark Mode
Most of the time you won't need to define styles for dark mode since all mixins support it out of the box. However, if you wish to create your own styles for dark mode there is a simple way to achieve it.

mixin | description
--|--
`mixin @dark-mode {}` | Insert dark mode style inside the curly braces.

## Borders

mixin | description
--|--
`@mixin separator` | 


## Spacing
### $posh-gap
When you apply gaps between elements. Use `$posh-gap`.