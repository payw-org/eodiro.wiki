# pageBase

This is a Vue mixin which all pages components should extend.

> **_NOTE:_** [EodiroPageBase](EodiroPageBase) is deprecated.

## Migration from EodiroPageBase to pageBase

Older
```js
import EodiroPageBase from '~/components/global/EodiroPageBase.vue'

export default {
  extends: EodiroPageBase
}
```

Newer
```js
import pageBase from '~/mixins/page-base'

export default {
  mixins: [pageBase]
}
```

## What it does?
It provides common functionalities across pages.

For now, it

- Saves and restores scroll position when the page is activated.