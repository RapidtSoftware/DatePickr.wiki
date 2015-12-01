# API
## Options
- datemin - The minimum date available to select. A `string` or `Date` object. The default value is `"1 Jan 1995"`.
- datemax - The maximum date available to select. A `string` or `Date` object. The default value is `"31 Dec 2035"`.
- draggable - `true` if you can select a date range by dragging. Otherwise `false`. The default value is `false`.
- showDragNote - `true` to show the note at the bottom that tells you how to continue selection on multiple months. Only works if `draggable` is set to `true`. The default value is `true`.
- dragNoteText - The text to show in the note at the bottom. The default value is `"Hold <kbd>shift</kbd> to continue selection on another month."`.
- dragKey - The key to hold to continue selection on another month. The default value is `16`.
- position - The position of the datepicker. Only works for an input. The default value is `bottom`.

##Events
- onChange - When the user selects a date.
- onHide - When the datepicker is hidden. Only works for an input.
- onShow - When the datepicker is shown. Only works for an input.
- onBeforeMonthChange - Right before the month is changed. The event object will contain the direction that the month went (`-1` for backward and `1` for forward) in `event.direction`.
- onMonthChange - When the month is changed. The event object will contain the direction that the month went (`-1` for backward and `1` for forward) in `event.direction`.