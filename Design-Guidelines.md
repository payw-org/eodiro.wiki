## Layouts

### default.vue

Nuxt.js has a notion of **_layouts_**. You can just consider it as an `App.vue` file on a traditional Vue app.

![iPhone SE](https://user-images.githubusercontent.com/19797697/62354100-115b1c80-b547-11e9-9978-5b2059f9c9f7.png)

Padding, margin, width, max-width and all other style attributes are already defined, so you don't have to think about them when you developing new pages. You can customize them by styling the root element of a component.


## Sass

Using **_Sass_** is a great way to style the web.

### `global-variables.scss`

```scss
@import '~/assets/styles/scss/global-variables.scss'
```

This file includes various predefined variables to be used across the app like fonts, colors, gaps, sizes and more.

### `global-mixins.scss`

```scss
@import '~/assets/styles/scss/global-mixins.scss'
```

This file includes useful mixins 

### `eodiro-ui.scss`

