## store/index

It contains basic states, mutations, actions and getters related to eodiro app itself like configurations, routeMap, history, scroll position and more.

### States

| Name | Type | Default | Description |
|--|--|--|--|
| `colorSchemeClassName` | `String` | `"light-mode"` | A color scheme mode's classname which will be injected into `html` tag. |
| `cachedComponents` | `Array<String>` | `[]` | Caches pages' components using `routeMap` to be also used in `keep-alive` attributes of `<nuxt />` and `<nuxt-child />`. |
| `appList` | `Array<String>` | `[...]` | eodiro's app name list. |