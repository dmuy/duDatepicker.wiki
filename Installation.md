## NPM
Install via npm:
```
npm i @dmuy/datepicker
```

Include in your app:
```javascript
import '@dmuy/datepicker/dist/duDatepicker.css'
import duDatepicker from '@dmuy/datepicker'
```

The package ships its own TypeScript definitions, so no `@types` package is needed:
```ts
import duDatepicker, { type DatePickerOptions } from '@dmuy/datepicker'
```

`import` loads the ES module build (`dist/duDatepicker.mjs`). `require()` loads the UMD build (`dist/duDatepicker.js`):
```javascript
const duDatepicker = require('@dmuy/datepicker')
```

### Vue
The Vue 2 and Vue 3 plugins are separate entry points. Both import the CSS themselves, so you don't need to import `duDatepicker.css`.

| Vue version | Import |
| --- | --- |
| Vue 2 | `import DuDatepicker from '@dmuy/datepicker/vue-datepicker'` |
| Vue 3 | `import DuDatepicker from '@dmuy/datepicker/vue3-datepicker'` |

The Vue 3 entry also exports the `DuDatepicker` component and the `vDuDatepicker` directive, which you can register one at a time. See [Usage (Vue)](https://github.com/dmuy/duDatepicker/wiki/Usage-(Vue)).

[Old version (with jQuery dependency)](https://npmjs.com/package/@dmuy/jquery-datepicker)

## CDN
Use one of these if you don't want to host the `js` and `css` files yourself:
### [UNPKG](https://unpkg.com/)
```
https://unpkg.com/@dmuy/datepicker@{version}/dist/duDatepicker.css
https://unpkg.com/@dmuy/datepicker@{version}/dist/duDatepicker.js
```
### [jsDelivr](https://www.jsdelivr.com/)
```
https://cdn.jsdelivr.net/npm/@dmuy/datepicker@{version}/dist/duDatepicker.css
https://cdn.jsdelivr.net/npm/@dmuy/datepicker@{version}/dist/duDatepicker.js
```
or from GitHub:
```
https://cdn.jsdelivr.net/gh/dmuy/duDatepicker@{version}/dist/duDatepicker.css
https://cdn.jsdelivr.net/gh/dmuy/duDatepicker@{version}/dist/duDatepicker.js
```
For production, use the minified files by adding `.min` to the file name (for example, `duDatepicker.min.js` and `duDatepicker.min.css`).

To use the picker as an ES module in the browser, without a bundler:
```html
<script type="module">
    import duDatepicker from 'https://cdn.jsdelivr.net/npm/@dmuy/datepicker@{version}/dist/duDatepicker.mjs'
</script>
```

***Note: Replace `{version}` with the version you want to use (for example, `3.0.0`). For the GitHub link, use the tag name (for example, `v3.0.0`).***

## Self Hosting
Copy `duDatepicker.css` and `duDatepicker.js` from the `dist` folder (or the minified `duDatepicker.min.css` and `duDatepicker.min.js`) and include them in your app:
```html
<link rel="stylesheet" type="text/css" href="{path-to}/duDatepicker.css">
<script type="text/javascript" src="{path-to}/duDatepicker.js"></script>
```
The script defines a global `duDatepicker` function.

***Note: Replace `{path-to}` with the absolute or relative path to the folder where you copied the files.***

## Browser support
v3 supports current browsers (see `browserslist` in `package.json`). Internet Explorer is no longer supported. If you need IE, use v2.