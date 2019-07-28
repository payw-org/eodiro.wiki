It contains basic states, mutations, actions and getters related to eodiro app itself like configurations, routeMap, history, scroll position and more.

## States

| Name | Type | Default | Description |
|--|--|--|--|
| `isFirstLoad` | `boolean` | `true` | If user loads the page for the first time. Reload is also included. |
| `colorSchemeClassName` | `string` | `"light-mode"` | A color scheme mode's classname which will be injected into `html` tag. |
| `lastScrollPosition` | `number` | `0` | Destination page's last scroll position. |
| `routeMap` | `object` | see below | A custom map for routing. Each item forms of `appName: [route1, route2, ...]`. |
| `prevPath` | `string` | `""` | Previous page's route name based on the `routeMap`. |
| `cachedComponents` | `array` | `[]` | Caches pages' components using `routeMap` to be also used in `keep-alive` attributes of `<nuxt />` and `<nuxt-child />`. |