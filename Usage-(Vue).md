## Script
In your `app.js`
```javascript
import Vue from 'vue'
import vueDatePicker from '@dmuy/datepicker/vue-datepicker'

// default
Vue.use(vueDatePicker)

// Or add some global options
Vue.use(vueDatePicker, { theme: 'dark', format: 'mmmm d, yyyy' })
```

## HTML
Use as a component (custom element)
```html
<!-- default -->
<du-datepicker />

<!-- with options -->
<du-datepicker :options="{ auto: true, format: 'yyyy-mm-dd' }" data-theme="red" data-maxdate="today" />
```

Use as directive
```html
<!-- default -->
<input type="text" v-du-datepicker />

<!-- with options -->
<input type="text" v-du-datepicker="{ auto: true, format: 'yyyy-mm-dd' }" data-theme="red" data-maxdate="today" />
```

## Nuxt
In the `plugins` folder, create `duDatepicker.js`
```javascript
import Vue from 'vue'
import vueDatePicker from '@dmuy/datepicker/vue-datepicker'

// default
Vue.use(vueDatePicker)

// Or add some global options
Vue.use(vueDatePicker, { theme: 'dark', format: 'mmmm d, yyyy' })
```

In `nuxt.config.js`
```javascript
export default {
  plugins: [
    '@/plugins/duDatepicker.js'
  ]
}
```