## Layouts

### default.vue

Nuxt.js has a notion of **_layouts_**. You can just consider it as an `App.vue` file on a traditional Vue app.

![iPhone SE](https://user-images.githubusercontent.com/19797697/62354100-115b1c80-b547-11e9-9978-5b2059f9c9f7.png)

Padding, margin, width, max-width and all other style attributes are already defined, so you don't have to think about them when you developing new pages. You can customize them by styling the root element of a component.


## Responsive Design
Only use `rem` when you define a size. The `rem`ed size will automatically changes based on devices' viewport width.

## Typography
### Headings
Only use `h1 ~ h3` when you create titles or headings. Don't use `h4 ~ h6`. If you want to apply headings' styles to other tags, add a classname corresponding to each tag.

**Headings on other elements**

class | corresponding tag | example
-- | -- | --
`.heading1` | `<h1></h1>` | `<div class="heading1"></div>`
`.heading2` | `<h2></h2>` | `<div class="heading2"></div>`
`.heading3` | `<h3></h3>` | `<div class="heading3"></div>`

### Paragraph
You can simply use `p` tags to create paragraphs.

**Paragraph on other elements**

class | corresponding tag | example
-- | -- | --
`.paragraph` | `<p></p>` | `<div class="paragraph"></div>`

## Colors

### Background Colors

### Text Colors

### Dark Mode


## Borders


## Spacing
