duDatepicker (`@dmuy/datepicker`) is a Material 3 inspired date picker for input elements, with date range and multiple dates modes. It is written in TypeScript and ships its own type definitions. Vue is optional.

- [Package manager](#package-manager)
- [CDN](#cdn)
- [Manual download](#manual-download)
- [Include in your page](#include-in-your-page)
- [Module bundlers (ES modules)](#module-bundlers-es-modules)
- [CommonJS](#commonjs)
- [TypeScript](#typescript)
- [Vue](#vue)
- [Available files](#available-files)
- [Upgrading from v2](#upgrading-from-v2)

## Package manager

```sh
npm install @dmuy/datepicker
```

```sh
yarn add @dmuy/datepicker
```

```sh
pnpm add @dmuy/datepicker
```

The old version, with the jQuery dependency, is [`@dmuy/jquery-datepicker`](https://npmjs.com/package/@dmuy/jquery-datepicker).

## CDN

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@dmuy/datepicker/dist/duDatepicker.min.css">
<script src="https://cdn.jsdelivr.net/npm/@dmuy/datepicker/dist/duDatepicker.min.js"></script>
```

The same files are on unpkg: `https://unpkg.com/@dmuy/datepicker/dist/`. To pin a version, add it after the package name, e.g. `@dmuy/datepicker@3.0.0`.

The files are also served from GitHub by tag: `https://cdn.jsdelivr.net/gh/dmuy/duDatepicker@v3.0.0/dist/duDatepicker.min.js`.

## Manual download

Download the package from the [releases page](https://github.com/dmuy/duDatepicker/releases) or copy these files from `dist/`:

- `duDatepicker.min.js`
- `duDatepicker.min.css`

## Include in your page

Add the stylesheet and the script, then initialize the picker on an input.

```html
<link rel="stylesheet" href="path/to/duDatepicker.min.css">

<input type="text" id="datepicker">

<script src="path/to/duDatepicker.min.js"></script>
<script>
    duDatepicker('#datepicker', { format: 'mmmm d, yyyy' });
</script>
```

The script exposes a single global function, `duDatepicker`. You can also skip the JavaScript and use the input's class and data attributes:

```html
<input type="text" class="duDatepicker-input" data-theme="teal" data-dark-mode="auto">
```
and call `duDatepicker()` once to initialize every input with that class.

> **Internet Explorer is no longer supported** as of v3.

## Module bundlers (ES modules)

Use this with Vite, webpack, Rollup, Parcel and similar tools.

```js
import duDatepicker from '@dmuy/datepicker'
import '@dmuy/datepicker/dist/duDatepicker.css'

duDatepicker('#datepicker', { format: 'mmmm d, yyyy' })
```

To use it as an ES module in the browser without a bundler:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@dmuy/datepicker@3.0.0/dist/duDatepicker.min.css">
<script type="module">
    import duDatepicker from 'https://cdn.jsdelivr.net/npm/@dmuy/datepicker@3.0.0/dist/duDatepicker.mjs'

    duDatepicker('#datepicker')
</script>
```

## CommonJS

```js
const duDatepicker = require('@dmuy/datepicker')
require('@dmuy/datepicker/dist/duDatepicker.css') // if your bundler handles CSS

duDatepicker('#datepicker')
```

The CommonJS and UMD builds return the `duDatepicker` function itself, as in v2.

## TypeScript

No `@types` package is needed.

```ts
import duDatepicker, { type DatePickerOptions } from '@dmuy/datepicker'
import '@dmuy/datepicker/dist/duDatepicker.css'

const options: DatePickerOptions = {
    format: 'mmmm d, yyyy',
    events: {
        dateChanged(data) {
            if ('date' in data) console.log(data._date, data.date)
        }
    }
}

duDatepicker('#datepicker', options)
duDatepicker('#datepicker', 'setValue', 'August 17, 2026')
duDatepicker('#daterange', { range: true })
duDatepicker('#daterange', 'setValue', [new Date(2026, 7, 1), new Date(2026, 7, 5)])
```

## Vue

Vue is an optional peer dependency (`^2.6.0 || ^3.0.0`). The Vue entry points import the stylesheet for you, so you don't need to import the CSS yourself.

### Vue 3

```js
import { createApp } from 'vue'
import DuDatepickerPlugin from '@dmuy/datepicker/vue3-datepicker'
import App from './App.vue'

createApp(App).use(DuDatepickerPlugin).mount('#app')
```

The `DuDatepicker` component and the `vDuDatepicker` directive are also exported for local registration:

```js
import { DuDatepicker, vDuDatepicker } from '@dmuy/datepicker/vue3-datepicker'
```

### Vue 2

```js
import Vue from 'vue'
import DuDatepickerPlugin from '@dmuy/datepicker/vue-datepicker'

Vue.use(DuDatepickerPlugin)
```

For component usage and Nuxt, see [Usage (Vue)](https://github.com/dmuy/duDatepicker/wiki/Usage-(Vue)).

## Available files

| Build | File |
| --- | --- |
| ES module (bundlers, `import`) | `dist/duDatepicker.mjs` |
| UMD (`<script>`, `require()`) | `dist/duDatepicker.js`, `dist/duDatepicker.min.js` |
| Stylesheet | `dist/duDatepicker.css`, `dist/duDatepicker.min.css` |
| Custom theme stylesheet | `dist/duDatepicker-theme.css`, `dist/duDatepicker-theme.min.css` |
| Type definitions | `dist/types/duDatepicker.d.ts` (ESM), `dist/duDatepicker.d.cts` (CJS) |
| Vue 2 plugin | `@dmuy/datepicker/vue-datepicker` |
| Vue 3 plugin | `@dmuy/datepicker/vue3-datepicker` |

`duDatepicker-theme.css` is only needed if you generate a custom theme from `src/themes/_format.scss` (`npm run build-theme`). See [Themes](https://github.com/dmuy/duDatepicker/wiki/Usage#themes).

## Upgrading from v2

Before moving an existing install to v3, note these changes:

- The `datechanged` event now carries the data on `event.detail` as well as `event.data`. `change` is still dispatched, but `onchange` is no longer.
- The `dark` theme is replaced by the `darkMode` option, which works with any theme.
- Custom theme CSS written for v2 must be rewritten with the `--dudp-*` custom properties.
- Dates are parsed by the `format` configuration alone, and impossible dates (`02/30/2026`) are rejected. `setValue` throws on a value that isn't a date in `format`.
- The picker follows the Material 3 design, and the Cancel button is shown by default (`cancelBtn: true`).
- Calling an unknown method name now throws.
- Internet Explorer is no longer supported.

The full list is in the [README](https://github.com/dmuy/duDatepicker#upgrading-from-v2).