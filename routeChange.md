> **_NOTE:_** Complicated logic or massive lines of code may affect the performance. Keep it as simple as possible.

This middleware runs every time the route changes. It does a few simple jobs listed below.

- Detect page reload(first load).
- Determine the route changing direction.
- Cache page components.
- Fetch and store [AppName](Terms/#appname) from page's meta.
- Detect a page's Banner mode where it is mini mode or not.