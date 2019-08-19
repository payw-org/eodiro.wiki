![banner_home_dark](https://user-images.githubusercontent.com/19797697/62003421-ad54e480-b151-11e9-9b81-24f7c40a25e2.png)

**eodiro Banner** is a new challenging UI design which is extending the original tile design of previous version of eodiro.


## Tiles
A heart of identities of eodiro. It automatically generates the enough number of tiles by calculating the size of the Banner. It is only visible at home.

For more information, read [Tiles](Tiles).

## Mini Mode
<img width="1276" alt="Screen Shot 2019-07-30 at 11 07 13 AM" src="https://user-images.githubusercontent.com/19797697/62095165-836b0180-b2ba-11e9-81e2-1626becf5ddb.png">

[Apps](Terms/#app) pages when it is scrolled down and all the chilren pages under the Apps should use **_mini mode_** to deliver users a tidy experience.

### intersectionObserver and Sentinel
A **_sentinel_** element is placed globally at a suitable distance from the top relatively to the Banner. Whenever it appears and disappears, an [intersectionObserver](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API) observes its visibility and toggles mini mode.

### How to apply forced mini mode?
Set an object key `bannerMode` to `'mini'` inside the chilren pages. For these pages, the banner always stays as mini mode. This is necessary for children pages and you must always apply this option for all of them.

```javascript
export default {
  meta: {
    bannerMode: 'mini'
  }
}
```

## Sizes
Check `_variables.scss` partial.

