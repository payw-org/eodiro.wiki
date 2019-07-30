![banner_home_dark](https://user-images.githubusercontent.com/19797697/62003421-ad54e480-b151-11e9-9b81-24f7c40a25e2.png)

**eodiro Banner** is a new navigation UI system that allows you to easily and beautifully fetch the current page's information and navigate through further routes.


## Tiles
A heart of identities of eodiro. It automatically generates the precise number of tiles by calculating the size of the Banner. Only visible at home.

For more information, visit [Tiles](Tiles) wiki page.

## Mini Mode
<img width="1276" alt="Screen Shot 2019-07-30 at 11 07 13 AM" src="https://user-images.githubusercontent.com/19797697/62095165-836b0180-b2ba-11e9-81e2-1626becf5ddb.png">

[Apps](Terms/#app) pages which are scrolled down and all the chilren pages under the Apps should use **_mini mode_** to deliver users a more simple and tidy experience.

### intersectionObserver and Sentinel
A **_sentinel_** element exists globally at a suitable distance from the top relatively to the Banner. Whenever it appears and disappears, an [intersectionObserver](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API) observes its visibility and toggles a mode.

### How to apply mini mode?
You have to set an object key `bannerMode` to `'mini'` inside the chilren pages.

```javascript
export default {
  meta: {
    bannerMode: 'mini'
  }
}
```


## Navigation
Pressing go back button in the navigation bar included in the Banner acts different from browser's go back button. If you start using the app from home and navigate through pages without any interception or reload, they work the same. But the go back button in the navigation always redirect to the proper page defined in the [`routeMap`](Terms/#routemap).