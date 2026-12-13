Calling `duDatepicker()` initializes the date picker. If no target is given, it looks for input elements with the class `duDatepicker-input`.
```javascript
duDatepicker(
  [target],     // optional; selector, input element, or array/NodeList of input elements
  [options],    // optional; date picker configurations (see below)
)

// Calling a built-in method (see Usage)
duDatepicker(target, method, ...params)   // i.e. duDatepicker('#datepicker', 'setValue', 'August 17, 2026')
```

To set the defaults for every date picker initialized afterwards, use `duDatepicker.defaults()`. Calling it again replaces the defaults set before:
```javascript
duDatepicker.defaults({ format: 'yyyy-mm-dd', theme: 'teal', clearBtn: true })
```

## Configurations
```javascript
{
  // Initial value, used when the input has none: a date string in `format` or a Date.
  // Range mode: two dates joined with `rangeDelim`, or a [from, to] pair. Multiple mode: a comma-separated string or an array
  value: null,
  // What the date picker selects: 'date', 'month' (the first of the month) or 'year' (January 1)
  type: 'date',
  // Format of the input value; month and year pickers default to 'mmmm yyyy' and 'yyyy'
  format: 'mm/dd/yyyy',
  // Format of the dates in the `dateChanged` data and the `data-value`/`data-range-*` attributes; defaults to `format`
  outFormat: null,
  // Format of the date shown in the header; month and year pickers default to 'mmm yyyy' and 'yyyy'
  // (`selectFormat`, the v2 name, still works)
  selectedFormat: 'D, mmm d',
  // Color theme: 'blue', 'red', 'green', 'teal', 'purple', 'indigo' or a custom one; the `data-theme` attribute takes precedence
  theme: 'blue',
  // Uses the dark variant of the theme; 'auto' follows the system setting. The `data-dark-mode` attribute takes precedence
  darkMode: false,
  // Selects the date on click and closes, without the OK button (single date mode)
  auto: false,
  // Shows the date picker as a popover below the input instead of a dialog
  inline: false,
  // Shows the Clear button
  clearBtn: false,
  // Shows the Cancel button
  cancelBtn: true,
  // Shows a button that moves the view to today's date
  todayBtn: false,
  // Shows years in the Buddhist Era (Gregorian year + 543)
  buddhistEra: false,
  // Closes the date picker when the overlay is clicked
  overlayClose: true,
  // Minimum selectable date: a string in `format`, a Date or 'today'; the `data-mindate` attribute takes precedence
  minDate: null,
  // Maximum selectable date: a string in `format`, a Date or 'today'; the `data-maxdate` attribute takes precedence
  maxDate: null,
  // Minimum selectable year
  minYear: null,
  // Maximum selectable year
  maxYear: null,
  // Number of years before the year in view listed in the years view
  priorYears: 50,
  // Number of years after the year in view listed in the years view
  laterYears: 25,
  // Dates and date ranges ('from-to') to disable, as strings in `format` or Dates (date picker only)
  disabledDates: [],
  // Days of the week to disable, by name (i.e. 'Monday', 'Mon', 'Mo') (date picker only)
  disabledDays: [],
  // Selects a date range
  range: false,
  // Delimiter between the two dates of a range value
  rangeDelim: '-',
  // What a click does once a range is complete: 'restart' starts a new range from the clicked date,
  // 'nearest' moves the nearest end of the range to it
  rangeReselect: 'restart',
  // Maximum number of days a range can span, both ends included (i.e. 7); null for no limit
  maxRange: null,
  // Input that displays the start date (range mode); selector or element
  fromTarget: null,
  // Input that displays the end date (range mode); selector or element
  toTarget: null,
  // Selects multiple dates
  multiple: false,
  // Callback functions (see below)
  events: {
    dateChanged: null,
    onRangeFormat: null,
    ready: null,
    shown: null,
    hidden: null
  },
  // Locale: a preset name ('en', 'ru', 'es', 'tr', 'fa', 'fr', 'de', 'ja', 'pt', 'vi', 'zh') or locale data
  i18n: 'en',
  // First day of the week (1 - 7; Monday - Sunday); defaults to the locale's
  firstDay: null,
  // Element, or selector of the element, the date picker is added to
  root: 'body'
}
```

Notes:
* **Month and year pickers:** `type: 'month'` and `type: 'year'` work with `multiple` but not with `range`. `minDate` and `maxDate` limit whole months and years. `disabledDates` and `disabledDays` apply only to the date picker.
* **Buddhist Era:** with `buddhistEra: true`, date strings (values, `minDate`, `maxDate`, `disabledDates`) are read as Buddhist Era too. `Date` objects, `minYear` and `maxYear` stay Gregorian.
* **TypeScript:** the options are typed as `DatePickerOptions`:
  ```ts
  import duDatepicker, { type DatePickerOptions } from '@dmuy/datepicker'
  ```

### Callback functions
In every callback, `this` is the date picker instance, which is also passed as the last argument.
```javascript
events: {
  /**
   * Called when the value changes, through the date picker or `setValue`
   * Parameters:
   *    data       - Data of the selected date(s). Properties starting with an underscore are Date objects;
   *                 the others are formatted with `outFormat` (or `format`). Values are null when cleared.
   *                   Default mode   { _date, date }
   *                   Range mode     { _dateFrom, dateFrom, _dateTo, dateTo, value } - value: the text shown on the input
   *                   Multiple mode  { _dates, dates } - in ascending order
   *    datepicker - The date picker instance
   */
  dateChanged(data, datepicker) {},

  /**
   * Returns the text to show on the input for a date range (range mode)
   * Parameters:
   *    from       - Date object of the start date
   *    to         - Date object of the end date
   *    datepicker - The date picker instance
   */
  onRangeFormat(from, to, datepicker) { return '' },

  /**
   * Called once the date picker is initialized
   */
  ready(datepicker) {},

  /**
   * Called after the date picker is shown
   */
  shown(datepicker) {},

  /**
   * Called after the date picker is hidden
   */
  hidden(datepicker) {}
}
```

## Formatting
The default date format is `mm/dd/yyyy`.

| Variable | Code   | Output       |
| -------- | ------ | ------------ |
| Month    | `m`    | 1 to 12      |
|          | `mm`   | 01 to 12     |
|          | `mmm`  | Jan          |
|          | `mmmm` | January      |
| Date     | `d`    | 1 to 31      |
|          | `dd`   | 01 to 31     |
| Day      | `D`    | Mon (Monday) |
|          | `DD`   | Monday       |
| Year     | `yy`   | 26           |
|          | `yyyy` | 2026         |

Text in square brackets is kept as is, i.e. `[Week of] mmm d`.

Month and day names come from the locale (`i18n`).

Set the format on initialization:
```javascript
duDatepicker('#datepicker', { format: 'mm-dd-yyyy' })
```
This gives a date like `10-31-2026` (October 31, 2026). `mmm dd, yyyy` gives `Oct 01, 2026`.

A format without a day (i.e. `mmmm yyyy`) is read as the first of the month. A format without a month (i.e. `yyyy`) is read as January 1.