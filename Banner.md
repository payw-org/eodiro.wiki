![banner_home_dark](https://user-images.githubusercontent.com/19797697/62003421-ad54e480-b151-11e9-9b81-24f7c40a25e2.png)

**eodiro Banner** is a new navigation UI system that allows you to easily and beautifully fetch the current page's information and navigate through further routes.


## Tiles
A heart of identities of eodiro. It automatically generates the precise number of tiles by calculating the size of the Banner. Only visible at home.

## Mini Mode


Chilren pages, the page components inside `<nuxt-child></nuxt-child>` for example, use **_mini mode_**

### intersectionObserver and Sentinel

A **_sentinel_** element exists globally at a suitable distance from the top relative to the Banner. Whenever it appears and disappears, an intersectionObserver observes its visibility and toggles the


## Navigation
Pressing go back button in the navigation bar included in the Banner acts different from browser's go back button. If you start using the app from home and navigate through pages without any interception or reload, they work the same. But the go back button in the navigation always redirect to the proper page defined in the [`routeMap`]().