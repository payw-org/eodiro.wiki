It contains basic states, mutations, actions and getters related to eodiro app itself like configurations, routeMap, history, scroll position and more.

## States

| Name | Type | Default | Description |
|--|--|--|--|
| `isFirstLoad` | `Boolean` | `true` | If user loads the page for the first time. Reload is also included. |
| `colorSchemeClassName` | `String` | `"light-mode"` | A color scheme mode's classname which will be injected into `html` tag. |
| `lastScrollPosition` | `Number` | `0` | Destination page's last scroll position. |
| `routeMap` | `Object` | [See more](Terms/#routemap) | A custom map for routing. Each item forms of `appName: [route1, route2, ...]`. |
| `prevPath` | `String` | `""` | Previous page's route name based on the `routeMap`. |
| `cachedComponents` | `Array<String>` | `[]` | Caches pages' components using `routeMap` to be also used in `keep-alive` attributes of `<nuxt />` and `<nuxt-child />`. |
| `routeDirection` | `String` | `""` | `"forward"` or `"backward"` |
| `currentAppName` | `String` | `""` | eodiro's current app name. [See more](Terms/#appname) about the AppName. |
| `appList` | `Array<String>` | `[...]` | eodiro's app name list. |