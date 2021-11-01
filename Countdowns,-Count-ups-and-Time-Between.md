# Countdowns and Count-ups in scw.lib.js
**Important information: The syntax was changed in v3.3.0, v3.4.0, and v3.5.0, however backwards compatibility is maintained (read: the old syntax still works). This article shows the new syntax.**

There is 1 function in scw.lib.js relating to countdowns and count-ups, namely,
`countdown (a, b, c, d, e)` which displays a countdown/count-up with #w #d #h #m #s, #d #h #m #s or #s.

## Countdown and Count-up mode
`a` refers to the identifier of the element in which you want it displayed.<br>
`b` refers to the time you want it to count down/up to. This defaults to January 1, 2022. Format for this is the ISO 8601 date format.<br>
`c` refers to the mode which this function is in. Use `uf` for count-up, and `dt` for countdown. Defaults to `dt`<br>
`d` refers to the unit of time used. Use `d` for decimal/metric time, and use `n` for normal time. Defaults to `n`.<br>
`e` refers to whether the display format is #w #d #h #m #s (for which you use `w`), #d #h #m #s (for which you use `d`) and #s (for which you use `s`). Defaults to `w`.
`f` refers to the custom message displayed when the count-up hasn't started or the countdown has ended.<br>

So, for example, doing `countdown("A", "2030-01-01T00:00:00+00:00", "uf", "d", "h", "Hasn't started yet")` would create a count-up from 1 January, 2030, at 12am, with timezone being Universal Time Coordinated (UTC), in decimal time, in the element which has the ID of `A`, with the format of #h #m #s. Before 1 January 2030 at 12am, its result would be "Hasn't started yet".
## Time Between mode
Time Between mode replaces the old timebtw(a, b, c, d, e, f) function. The functionality of the `a`, `d` and `e` tags are the same. However, in Time Between mode,
`b` refers to the time you want to start counting from, in ISO 8601 format.<br>
`c` refers to the time you want to stop counting to, thus getting the time between those two times, also in ISO 8601 format.<br>
`f`'s functionality has been disabled as its result would only display if the wrong syntax was used.<br>

To use Time Between mode, use a `c` value which is a time in ISO 8601 format instead of the usual `"dt"` of `"uf"`. For example, you can use `countdown("A", "2000-01-01T00:00:00+00:00", "2020-01-01T00:00:00+00:00", "d", "d") to display the time between 1 January, 2000, at 12am, and 1 January, 2020, at 12am, in decimal time, in the element which has the ID of `A`, with the format of #d #h #m #s.