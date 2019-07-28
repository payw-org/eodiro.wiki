> **_NOTE:_** Every Vue component in `pages` directory should extends this component because it includes some common functionalities which are essential across the whole app.

## Remembering Scroll Position
It stores a cached page's last scroll position in `$options.meta.lastScrollPosition`.

`0` when destroyed, `window.scrollY` when deactivated.

## Hiding Banner Fax After Transition
[Banner Fax](Banner#banner-fax) should be hidden after the transition on every page.