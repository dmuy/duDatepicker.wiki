The Vue plugins register a `<du-datepicker />` component and a `v-du-datepicker` directive. Both render or attach to a plain text `<input>`. The plugin entry points import the stylesheet themselves, so you don't need to import `duDatepicker.css`.

| Vue version | Import |
| --- | --- |
| Vue 2 | `@dmuy/datepicker/vue-datepicker` |
| Vue 3 | `@dmuy/datepicker/vue3-datepicker` |

## Plugin
### Vue 2
In your `app.js`
```javascript
import Vue from 'vue'
import vueDatePicker from '@dmuy/datepicker/vue-datepicker'

// default
Vue.use(vueDatePicker)

// Or add some global options
Vue.use(vueDatePicker, { theme: 'teal', format: 'mmmm d, yyyy' })
```

### Vue 3
In your `app.js`
```javascript
import { createApp } from 'vue'
import vueDatePicker from '@dmuy/datepicker/vue3-datepicker'

const app = createApp({
  /* root component options */
})

// default
app.use(vueDatePicker)

// Or add some global options
app.use(vueDatePicker, { theme: 'teal', format: 'mmmm d, yyyy' })
```
The options passed to `use()` are the same as calling `duDatepicker.defaults()`: they apply to every date picker initialized afterwards. See [Options](https://github.com/dmuy/duDatepicker/wiki/Options).

#### Registering the component or directive on its own
The Vue 3 entry also exports the component and the directive, so you can register them locally instead of installing the plugin:
```html
<script setup>
import { DuDatepicker, vDuDatepicker } from '@dmuy/datepicker/vue3-datepicker'
</script>

<template>
  <DuDatepicker :options="{ format: 'yyyy-mm-dd' }" />
  <input type="text" v-du-datepicker="{ format: 'yyyy-mm-dd' }" />
</template>
```

### TypeScript
Both entries ship type definitions. Options are typed as `DatePickerOptions`:
```ts
import type { DatePickerOptions } from '@dmuy/datepicker'

const options: DatePickerOptions = { auto: true, format: 'yyyy-mm-dd' }
```

### Nuxt
The date picker needs the DOM, so register it in a client-only plugin.

In the `plugins` folder, create `duDatepicker.js` and paste the Vue 2 script above (only use one line of `Vue.use()`)

In `nuxt.config.js`
```javascript
export default {
  plugins: [
    { src: '@/plugins/duDatepicker.js', mode: 'client' }
  ]
}
```

### Nuxt 3
Create a plugin file `plugins/duDatepicker.client.js`. The `.client` suffix makes it run in the browser only.
```javascript
import vueDatePicker from '@dmuy/datepicker/vue3-datepicker'

export default defineNuxtPlugin((nuxtApp) => {
  // default
  nuxtApp.vueApp.use(vueDatePicker)
  // or add some global options
  nuxtApp.vueApp.use(vueDatePicker, { theme: 'teal', format: 'mmmm d, yyyy' })
})
```
*Note: This method is not yet tested.*

## Markup

### Component
Use as a component (custom element)
```html
<!-- default -->
<du-datepicker />

<!-- with options -->
<du-datepicker :options="{ auto: true, format: 'yyyy-mm-dd' }" data-theme="red" data-maxdate="today" />
```
Attributes such as `data-theme`, `data-maxdate`, `id`, `class` and `placeholder` are placed on the rendered input.

***Note: `options` is read once, when the component is mounted. Changing it afterwards has no effect; use the built-in methods below to update the date picker.***

#### Callbacks
The callbacks in `events` can be passed in `options`, or as props of the component:
```html
<du-datepicker :date-changed="onChanged" :ready="onReady" :shown="onShown" :hidden="onHidden" :on-range-format="formatRange" />
```
A prop takes precedence over the same callback in `options.events`. See [Callback functions](https://github.com/dmuy/duDatepicker/wiki/Options#callback-functions).

#### Events
The component emits `datechanged` with the DOM event. The data is in `detail`, with the same shape as the `dateChanged` callback's `data`:
```html
<du-datepicker @datechanged="onDateChanged" />
```
```javascript
// Vue 3 (Vue 2 is the same, in `methods`)
function onDateChanged(e) {
  console.log(e.detail)   // { _date, date }
  console.log(e.target.value)
}
```
In Vue 2, `v-model` is not supported on the component; use `@datechanged` instead.

#### Calling built-in methods
Add a `ref` property to the component:
```html
<du-datepicker ref="datepicker" />
```
Call a method:
```javascript
// Vue 2 and the Options API
this.$refs.datepicker.setTheme('teal')

// set value
this.$refs.datepicker.setValue('12/01/2026')

// call multiple setters
this.$refs.datepicker.set({
  setTheme: 'teal',
  setValue: '12/01/2026'
})
```
With `<script setup>` in Vue 3:
```html
<script setup>
import { ref } from 'vue'

const datepicker = ref(null)
const reset = () => datepicker.value.setValue(null)
</script>

<template>
  <du-datepicker ref="datepicker" />
  <button @click="reset">Clear</button>
</template>
```
The component has these methods:

`show`, `hide`, `destroy`, `setValue`, `setTheme`, `setDarkMode`, `setMinDate`, `setMaxDate`, `setMinYear`, `setMaxYear`, `setPriorYears`, `setLaterYears`, `setDisabled`, `setDisabledDays`, `setMaxRange`, `setI18n` and `set`.

See the list of built-in methods here: [built-in methods](https://github.com/dmuy/duDatepicker/wiki/Usage#usable-built-in-methods)

### Directive
Use as a directive on an `<input>`
```html
<!-- default -->
<input type="text" v-du-datepicker />

<!-- with options -->
<input type="text" v-du-datepicker="{ auto: true, format: 'yyyy-mm-dd' }" data-theme="red" data-maxdate="today" />
```
The directive initializes the date picker when the element is added, and destroys it when the element is removed. The options are read once, as with the component. Listen to the `datechanged` event with `@datechanged` (Vue 3 only passes it through on native elements, so use `events.dateChanged` in the options if it doesn't fire in your setup), or call the built-in methods with `duDatepicker('#id', 'setValue', ...)`.