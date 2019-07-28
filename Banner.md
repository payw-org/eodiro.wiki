![banner_home_dark](https://user-images.githubusercontent.com/19797697/62003421-ad54e480-b151-11e9-9b81-24f7c40a25e2.png)

**eodiro Banner** is a new navigation UI system that allows you to easily and beautifully fetch the current page's information and navigate through further routes.


## Tiles
A heart of identities of eodiro. It automatically generates the precise number of tiles by calculating the size of the Banner. Only visible at home.


## Transition
The Banner smoothly transform its position based on the route you're trying to go.

### Direction

**Forward**

The app always scrolls to top when you go forward. Home -> Preferences, Vacant Building -> Vacant Floor, for examples.

**Backward**

Router caches the components included in the previous pages you've been to and remembers each page's scroll position when you move forward. And the Banner decides where and how to transform itself using these stored scroll positions when you go back.

### Banner Fax
Since the Banner is a globally shared single component, it's not easy to transform and revert the position without a trade-off where it sometimes flickers while changing its `position`, `top` and `transform` attributes immediately. So we added another Banner component which looks the same as the original one. We call it **Banner Fax**. It doesn't include the Tiles to prevent wasting energy and to improve the performance.

### Life Cycle
1. Trigger transition at [`route-change`](RouteChange) middleware
2. Show Banner Fax
3. Hide Banner
4. Calculate the movement
5. Shift Banner Fax
6. Show Banner after page loads
7. Hide Banner Fax

`2 ~ 5` run at Banner Fax component and `6 ~ 7` run at [EodiroPageBase](EodiroPageBase).



## Navigation
Pressing go back button in the navigation bar included in the Banner acts different from browser's go back button. If you start using the app from home and navigate through pages without any interception or reload, they work the same. But the go back button in the navigation always redirect to the proper page defined in the [`routeMap`]().