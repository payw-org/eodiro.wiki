## App

Apps indicate top level functions listed in the eodiro's home page, including home itself. Each App has its own icon and the [Banner](Banner) is large on these Apps' starting page. Banner becomes a mini mode for further children routes.


### AppName

- home
- preferences
- vacant
- class-search
- meal
- review
- donation
- inquiry


## Banner

[See more](Banner)


## routeMap

It is needed to know the previous page using current app name and current route name.

```javascript
const routeMap = {
  appName1: ['app1-route1', 'app1-route2', ...],
  appName2: ['app2-route1', 'app2-route2', ...],
  ...
}
```