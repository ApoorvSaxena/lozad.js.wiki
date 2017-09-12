**Index**:
- [Does lazy loading of image impacts SEO?](#does-lazy-loading-of-image-impacts-seo)
- [How to load elements normally when JavaScript is disabled?](#how-to-load-images-normally-when-javascript-is-disabled)
- [Is it possible to check if elements have been lazy loaded by Lozad?](#is-it-possible-to-check-if-elements-have-been-lazy-loaded-by-lozad)

### Does lazy loading of image impacts SEO?
#### Answer
Not sure, while Google mentions that it [executes JavaScript](https://webmasters.googleblog.com/2014/05/understanding-web-pages-better.html) while indexing a webpage via it's crawlers, several individuals have experienced a decrease in their webpage ranking when the site loads content via JavaScript. To avoid this situation and to tackle the worst case scenario which is when JavaScript is disabled, read the [following answer](#how-to-load-images-normally-when-javascript-is-disabled) mentioning the use of `<noscript>` element to share the actual source of images to crawlers.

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