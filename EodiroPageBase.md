> **_NOTE:_** This Vue component is deprecated. Migrate to [pageBase](pageBase) mixin instead.

## Remembering Scroll Position
It stores a cached page's last scroll position in `$options.meta.lastScrollPosition`.

`0` when destroyed, `window.scrollY` when deactivated.