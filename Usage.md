To create a date picker, just call `duDatepicker()`:
```javascript
// Initializes a date picker for each input element with the class name 'duDatepicker-input'
duDatepicker();

// Initializes a date picker using the specified query selector
duDatepicker('#datepicker');

// Initializes a date picker using the matched input element
duDatepicker(document.querySelector('#datepicker'));

// Initializes a date picker for each matched input element
duDatepicker(document.querySelectorAll('.datepicker'));
```
See [Options](https://github.com/dmuy/duDatepicker/wiki/Options) for every configuration.

## Using configuration
During initialization, you can also specify the min and max date.
```javascript
duDatepicker('#datepicker', { minDate: 'today', maxDate: '10/30/2026' });
```
If you specify `minDate` and/or `maxDate` and also place `data-mindate` and/or `data-maxdate` on the input element, the attribute takes precedence. For example, with `minDate: 'today'` in the config and `data-mindate="01/20/2026"` on the input, the min date for that input is `01/20/2026`.

### Setting defaults
You can set the default configurations globally by calling `duDatepicker.defaults()`. It applies to date pickers initialized afterwards, and replaces defaults set by an earlier call.
```javascript
duDatepicker.defaults({ auto: true, theme: 'teal', format: 'mmmm d, yyyy' });
```

### Month and year pickers
`type: 'month'` selects a month and `type: 'year'` a year. The value is the first of the month, or January 1 of the year.
```javascript
duDatepicker('#month', { type: 'month' });   // i.e. 'August 2026'
duDatepicker('#year', { type: 'year' });     // i.e. '2026'
```
`format` defaults to `mmmm yyyy` and `yyyy`, and `selectedFormat` to `mmm yyyy` and `yyyy`, unless you set them. A month picker's previous/next arrows change the year, and its month and year button opens the years view. Both pickers work with `multiple`, but not with `range`. `minDate` and `maxDate` limit whole months and years: a month can be picked if any of its days is within the limits. `disabledDates` and `disabledDays` only apply to the date picker.

### Inline popover
By default the picker opens as a dialog centered on the screen. Set `inline: true` to show it as a popover below the input:
```javascript
duDatepicker('#datepicker', { inline: true });
```

## Usable built-in methods
Below are the built-in methods you can use. If the date picker is not initialized yet, calling a method initializes it first (except `destroy`, which does nothing on an input that was never initialized). An unknown method name throws an error.

`setValue` - Sets the (selected) value of the date picker. It accepts a `Date` or a string following the `format` configuration. In range mode it takes a `[from, to]` pair or two dates joined with `rangeDelim`, and in multiple mode an array.
```javascript
// default
duDatepicker('#datepicker', 'setValue', '08/01/2026');
duDatepicker('#datepicker', 'setValue', new Date(2026, 7, 1));
// date range mode
duDatepicker('#daterange', 'setValue', '08/01/2026-08/05/2026');
duDatepicker('#daterange', 'setValue', [new Date(2026, 7, 1), new Date(2026, 7, 5)]);
// clear the value
duDatepicker('#datepicker', 'setValue', null);
```
An invalid value throws an error. `setValue` fires the `dateChanged` callback and the `datechanged` event; the instance's `setValue(value, false)` sets the value without firing them (see [Using the instance](#using-the-instance)).

`show` - Programmatically shows the date picker
```javascript
duDatepicker('#datepicker', 'show');
```

`hide` - Programmatically hides the date picker
```javascript
duDatepicker('#datepicker', 'hide');
```

`destroy` - Removes the date picker plugin. The input's `readOnly` and `hidden` states (and those of the range target inputs) are restored.
```javascript
duDatepicker('#datepicker', 'destroy');
```

`setMinDate` - Sets the `minDate` configuration (a string in `format`, a `Date`, `'today'`, or `null` to remove)
```javascript
duDatepicker('#datepicker', 'setMinDate', 'today');
```

`setMaxDate` - Sets the `maxDate` configuration
```javascript
duDatepicker('#datepicker', 'setMaxDate', new Date(2026, 11, 31));
```

`setMinYear` - Sets the `minYear` configuration
```javascript
duDatepicker('#datepicker', 'setMinYear', 1990);
```

`setMaxYear` - Sets the `maxYear` configuration
```javascript
duDatepicker('#datepicker', 'setMaxYear', 2030);
```

`setPriorYears` - Sets the `priorYears` configuration
```javascript
duDatepicker('#datepicker', 'setPriorYears', 20);
```

`setLaterYears` - Sets the `laterYears` configuration
```javascript
duDatepicker('#datepicker', 'setLaterYears', 10);
```

`setTheme` - Sets the `theme` configuration
```javascript
duDatepicker('#datepicker', 'setTheme', 'teal');
```

`setDarkMode` - Sets the `darkMode` configuration (`true`, `false` or `'auto'`)
```javascript
duDatepicker('#datepicker', 'setDarkMode', true);
```

`setDisabled` - Sets the `disabledDates` configuration
```javascript
duDatepicker('#datepicker', 'setDisabled', ['11/10/2026', '11/15/2026']);
```

`setDisabledDays` - Sets the `disabledDays` configuration
```javascript
duDatepicker('#datepicker', 'setDisabledDays', ['Sun', 'Sat']);
```

`setMaxRange` - Sets the `maxRange` configuration (range mode; `null` for no limit)
```javascript
duDatepicker('#daterange', 'setMaxRange', 7);
```

`setI18n` - Sets the internationalization (`i18n`) configuration
```javascript
// string
duDatepicker('#datepicker', 'setI18n', 'ru');
// object
duDatepicker('#datepicker', 'setI18n', duDatepicker.i18n.ru);
// custom
duDatepicker('#datepicker', 'setI18n', new duDatepicker.i18n.Locale(months, null, days, null, null, 1));
```

### Calling multiple methods
You can call several 'setter' methods at once by calling `set`:
```javascript
duDatepicker('#datepicker', 'set', {
  setTheme: 'blue',
  setI18n: 'ru',
  setDisabledDays: ['Sun', 'Sat']
});
```
The object key is the name of the built-in method you want to call, and the value is its parameter. `show`, `hide` and `destroy` can't be used with `set`.

### Using the instance
The date picker instance is passed to the `ready`, `dateChanged`, `shown`, `hidden` and `onRangeFormat` callbacks, and is `this` in them. It also has these methods:
```javascript
picker.formatDate(new Date(2026, 7, 1))                 // '08/01/2026' - uses `format`
picker.formatDate(new Date(2026, 7, 1), 'mmmm d, yyyy') // 'August 1, 2026'
picker.parseDate('08/01/2026')                          // Date, or null if the string doesn't match
picker.setValue('08/01/2026', false)                    // sets the value without firing the change events
```

## Min and Max
You can also specify the minimum and/or maximum date the user can select.
Just specify `data-mindate` and/or `data-maxdate` attributes on your `input` element. The acceptable values are `today` or a date in the `format` configuration (the examples below use the default, `mm/dd/yyyy`):
```html
<!-- Dates enabled from the current date onwards. -->
<input type="text" id="datepicker" data-mindate="today"/>
<!-- Dates enabled from October 30, 2026 onwards. -->
<input type="text" id="datepicker" data-mindate="10/30/2026"/>
<!-- Dates enabled up to the current date. -->
<input type="text" id="datepicker" data-maxdate="today"/>
<!-- Dates enabled up to October 30, 2026. -->
<input type="text" id="datepicker" data-maxdate="10/30/2026"/>
```
You can specify both to create a specific range of acceptable dates:
```html
<!-- Dates enabled from January 1 to February 1, 2026 -->
<input type="text" id="datepicker" data-mindate="1/1/2026" data-maxdate="2/1/2026"/>
```

Or through the js configuration:
```javascript
duDatepicker('#datepicker', { minDate: 'today', maxDate: '10/30/2026' });
```
`minDate` and `maxDate` also accept a `Date`:
```javascript
duDatepicker('#datepicker', { minDate: new Date(2026, 0, 1), maxDate: new Date(2026, 1, 1) });
```
`minYear` and `maxYear` limit the years listed in the years view and the selectable dates by year.

## Disabling specific dates and/or days
To disable specific date(s) or date range(s) use the `disabledDates` configuration:
```javascript
// disables the specific dates on the picker
duDatepicker('#datepicker', { disabledDates: ['10/30/2026', '11/12/2026'] });

// disables dates from 10/01/2026 up to 10/15/2026 and 11/01/2026 up to 11/15/2026 on the picker
duDatepicker('#datepicker', { disabledDates: ['10/01/2026-10/15/2026', '11/01/2026-11/15/2026'] });

// mixed
duDatepicker('#datepicker', { disabledDates: ['10/30/2026', '11/01/2026-11/15/2026'] });
```
***Note: The date(s) should be written in the same format as the datepicker format (specified by the `format` configuration).***

To disable specific days of the week use the `disabledDays` configuration:
```javascript
// disables all Mondays, Tuesdays and Wednesdays on the picker
duDatepicker('#datepicker', { disabledDays: ['Monday', 'Tue', 'We'] });
```

## Date Range
To enable date range, set the `range` configuration to `true`. The attributes `data-range-from` and `data-range-to` are added to the input element automatically.
```javascript
duDatepicker('#daterange', { range: true });
```
If you are using a custom `format` with a dash (`-`), change `rangeDelim` to avoid a conflict when formatting or parsing.
```javascript
duDatepicker('#daterange', { format: 'yyyy-mm-dd', range: true, rangeDelim: '/' });
```
By default, the displayed value of a date range is `datefrom-dateto`, and a single date if `dateFrom` equals `dateTo`. To customize the value displayed in the input, use the `events.onRangeFormat` callback function.
```javascript
duDatepicker('#daterange', {
  format: 'mmmm d, yyyy', range: true,
  events: {
    onRangeFormat: function(from, to) {
      var fromFormat = 'mmmm d, yyyy', toFormat = 'mmmm d, yyyy';

      if (from.getMonth() === to.getMonth() && from.getFullYear() === to.getFullYear()) {
        fromFormat = 'mmmm d'
        toFormat = 'd, yyyy'
      } else if (from.getFullYear() === to.getFullYear()) {
        fromFormat = 'mmmm d'
        toFormat = 'mmmm d, yyyy'
      }

      return from.getTime() === to.getTime() ?
        this.formatDate(from, 'mmmm d, yyyy') :
        [this.formatDate(from, fromFormat), this.formatDate(to, toFormat)].join('-');
    }
  }
})
```
The above code formats the displayed value like `August 15, 2026` (from and to are equal), `August 1-5, 2026`, `August 28-September 5, 2026` or `December 30, 2026-January 2, 2027`.

### Limiting the range length
`maxRange` is the maximum number of days a range can span, both ends included:
```javascript
// at most one week
duDatepicker('#daterange', { range: true, maxRange: 7 });
```

### Reselecting a range
Once a range is complete, `rangeReselect` decides what a click does:
```javascript
// 'restart' (default): the clicked date starts a new range
// 'nearest': the clicked date replaces the nearest end of the range
//            (the start if it is before the range, the end if it is after)
duDatepicker('#daterange', { range: true, rangeReselect: 'nearest' });
```

### Setting default value
Concatenate `from` and `to` with a delimiter (default is `-`) following the `format` configuration (default is `mm/dd/yyyy`):
```html
<input type="text" id="daterange" value="08/01/2026-08/05/2026">
```
Or via the `value` configuration:
```javascript
duDatepicker('#daterange', { range: true, value: '08/01/2026-08/05/2026' })
duDatepicker('#daterange', { range: true, value: [new Date(2026, 7, 1), new Date(2026, 7, 5)] })
```

### Using two input elements
For situations where you need two input elements representing a date range (from and to), here's a workaround:
```html
<input type="text" id="daterange" hidden>
<input type="text" id="range-from">
<input type="text" id="range-to">
```
```javascript
duDatepicker('#daterange', {
  range: true, clearBtn: true, fromTarget: '#range-from', toTarget: '#range-to'
});
```
The above script uses the `fromTarget` and `toTarget` configurations as the display input elements.

## Multiple Date Select
To enable multiple date selection, set the `multiple` configuration to `true`.
```javascript
duDatepicker('#dateinput', { multiple: true })

// with default value
duDatepicker('#dateinput', { multiple: true, format: 'mm/dd/yyyy', value: ['08/01/2026', '08/29/2026'] })

// setting the value
duDatepicker('#dateinput', 'setValue', ['08/01/2026', '08/29/2026'])
```

## Internationalization
The date picker offers the following `i18n` presets:
| Language          | Usage (object or string)          |
| ----------------- | --------------------------------- |
| English (default) | `duDatepicker.i18n.en` or `'en'`  |
| Russian           | `duDatepicker.i18n.ru` or `'ru'`  |
| Spanish           | `duDatepicker.i18n.es` or `'es'`  |
| Turkish           | `duDatepicker.i18n.tr` or `'tr'`  |
| Persian           | `duDatepicker.i18n.fa` or `'fa'`  |
| French            | `duDatepicker.i18n.fr` or `'fr'`  |
| German            | `duDatepicker.i18n.de` or `'de'`  |
| Japanese          | `duDatepicker.i18n.ja` or `'ja'`  |
| Portuguese        | `duDatepicker.i18n.pt` or `'pt'`  |
| Vietnamese        | `duDatepicker.i18n.vi` or `'vi'`  |
| Chinese           | `duDatepicker.i18n.zh` or `'zh'`  |

***Disclaimer: As of writing, the preset list is based on the top 11 [Languages used on the Internet](https://en.wikipedia.org/wiki/Languages_used_on_the_Internet#Content_languages_for_websites)***

To use the presets, access them via `duDatepicker.i18n` or use their code.
```javascript
// sets the language to Russian
duDatepicker('#datepicker', { i18n: 'ru' });
duDatepicker('#datepicker', { i18n: duDatepicker.i18n.ru });
```

### Custom i18n
You can also pass your own `i18n` object with the following format:
```javascript
{
  // required; array of month names
  months: [],
  // required; array of 3-character month names
  shortMonths: [],
  // required; array of day names, starting on Sunday
  days: [],
  // required; array of 3-character day names, starting on Sunday
  shortDays: [],
  // required; array of 2-character day names, starting on Sunday
  shorterDays: [],
  // optional; array of single-letter day names shown above the calendar; defaults to `shorterDays`
  narrowDays: [],
  // required; first day of the week (1 - 7; Monday - Sunday); this gets overridden by `config.firstDay`
  firstDay: 1,
  // optional; texts of the date picker (if not specified, English text will be used)
  dict: {
    // OK button text
    btnOk: '',
    // Cancel button text
    btnCancel: '',
    // Clear button text
    btnClear: '',
    // Today button label
    btnToday: '',
    // Header headline of the date picker (default 'Select date')
    headline: '',
    // Header headline of the month picker
    headlineMonth: '',
    // Header headline of the year picker
    headlineYear: '',
    // Placeholder for the start of an unfinished range
    startDate: '',
    // Placeholder for the end of an unfinished range
    endDate: ''
  }
}
```
Or create it via [`duDatepicker.i18n.Locale()`](https://github.com/dmuy/duDatepicker/blob/master/src/i18n.ts), whose arguments are, in order: `months`, `shortMonths`, `days`, `shortDays`, `shorterDays`, `firstDay`, `dict` and `narrowDays`. Pass `null` to have `shortMonths`, `shortDays` or `shorterDays` made from the full names.
```javascript
// custom i18n config
var months = 'gennaio_febbraio_marzo_aprile_maggio_giugno_luglio_agosto_settembre_ottobre_novembre_dicembre'.split('_'),
    days = 'domenica_lunedì_martedì_mercoledì_giovedì_venerdì_sabato'.split('_');

duDatepicker('#datepicker', {
  i18n: new duDatepicker.i18n.Locale(months, null, days, null, null, 1)
});
```

## Event handling
The event `datechanged` is fired on the input element after the date is changed in the date picker (or through `setValue`). A standard `change` event is fired too.
You can use this to get the new date value:
```javascript
duDatepicker('#datepicker', { format: 'mm-dd-yyyy' })
// listen to event
document.querySelector('#datepicker').addEventListener('datechanged', function(e) {
  // e.detail contains the same properties as the 'data' parameter in the 'dateChanged' callback
  console.log(e.detail);
  // this will log the input value
  console.log(this.value);
})
```
The event data is in `e.detail`. `e.data` still works for v2 listeners. The data shape depends on the mode: `{ _date, date }` by default, `{ _dateFrom, dateFrom, _dateTo, dateTo, value }` in range mode and `{ _dates, dates }` in multiple mode.

If the `outFormat` configuration is specified, the `date` value differs from the input value. Otherwise, the `format` configuration is used to format the date.

Or you can use the `events.dateChanged` callback configuration to catch the date selection changes.

## Themes
You can specify the color theme of the date picker by adding the `theme` option upon initialization:
```javascript
duDatepicker('#datepicker', { theme: 'green' });
```
Or by adding a `data-theme` attribute on the input element:
```html
<input type="text" id="datepicker" data-theme="teal"/>
```
***Note: If the `data-theme` attribute is used, the `theme` configuration is overridden.***

Predefined themes are `blue`, `red`, `green`, `teal`, `purple` and `indigo`. If you don't specify the theme, the default theme (`blue`) is used.

### Dark mode
Every theme has a dark variant, turned on with the `darkMode` option, the `setDarkMode` method, or per input with the `data-dark-mode` attribute (`data-dark-mode="false"` turns it off). The attribute takes precedence over the option. Set either to `'auto'` to follow the system setting (`prefers-color-scheme`), switching live when it changes:
```javascript
duDatepicker('#datepicker', { theme: 'teal', darkMode: true })
duDatepicker('#other', { theme: 'teal', darkMode: 'auto' })
duDatepicker('#other', 'setDarkMode', false)
```
```html
<input class="duDatepicker-input" data-theme="teal" data-dark-mode>
<input class="duDatepicker-input" data-theme="teal" data-dark-mode="auto">
```
***Note: `theme: 'dark'` (v2) still works and gives the default palette in dark mode.***

### Custom theme
The picker's colors are CSS custom properties, so a theme can be written in plain CSS:
```css
.dudp__wrapper[data-theme='brand'] {
    --dudp-primary: #00639b;              /* selected date, today, buttons */
    --dudp-on-primary: #fff;
    --dudp-range: #cde5ff;                /* band between the ends of a range */
    --dudp-on-range: #001d32;
    --dudp-range-preview: rgba(26,28,30,.08);
    --dudp-surface: #eef1f6;              /* dialog */
    --dudp-on-surface: #1a1c1e;
    --dudp-on-surface-variant: #42474e;   /* headline, month and year, arrows */
    --dudp-outline-variant: #c2c7cf;      /* divider */
    --dudp-error: #ba1a1a;                /* Clear button */
}
```
```javascript
duDatepicker('#datepicker', { theme: 'brand' });
```
Any property left out falls back to the default palette. Dark mode adds the `dudp--dark` class to the wrapper, so a theme's dark variant goes in a `.dudp__wrapper[data-theme='brand'].dudp--dark` rule.

To derive a theme, light and dark, from a single color with Sass instead, edit `src/themes/_format.scss`:
```scss
@use 'theme';

// theme name, primary color (dark enough for white text on top of it)
@include theme.theme('yellow', #7c5800);

// any token can be overridden too:
// @include theme.theme('yellow', #7c5800) {
//     --dudp-range: #ffdea6;
// }
```
Then run `npm run build-theme`. This compiles `dist/duDatepicker-theme.css` and `dist/duDatepicker-theme.min.css`; include the one you want after `duDatepicker.css`.

## Keyboard
Enter on the input opens the picker. In the calendar, the arrow keys move between dates, Home/End go to the start/end of the week, PageUp/PageDown change the month (with Shift, the year), Enter or Space selects, and Escape closes. The month and year button opens the years view, then the months view.

## Remember
The stylesheet imports the Roboto font. Comment or remove the line shown below in `src/duDatepicker.scss` (and rebuild the css) if you already have a link to the Roboto font.
```css
@import url('https://fonts.googleapis.com/css?family=Roboto:400,500&display=swap');
```