**Index**:
- [How to load elements normally when JavaScript is disabled?](#how-to-load-images-normally-when-javascript-is-disabled)
- [How to check if elements have been lazy loaded by Lozad](#how-to-check-if-elements-have-been-lazy-loaded-by-lozadjs)

### How to load images normally when JavaScript is disabled?
#### Solution
Use [noscript](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/noscript) element in HTML to load elements normally when JavaScript is disabled in browser. 
```html
<!-- LazyLoaded using JS -->
<img class="lozad" data-src="image.png" />

<!-- Loaded when JS is disabled -->
<noscript><img src="image.png" /></noscript>
```

### Is it possible to check if elements have been lazy loaded by Lozad?

#### Solution
Yes, `Lozad.js` adds `data-loaded="true"` attribute to the elements that have been lazy loaded.

```html
<img class="lozad" data-src="image.png" src="image.png" data-loaded="true" />
```