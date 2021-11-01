# Countdowns and Count-ups in scw.lib.js
**Important information: The syntax was changed in v3.3.0, v3.4.0, and v3.5.0, however backwards compatibility is maintained (read: the old syntax still works). This article shows the new syntax.**

There is 1 function in scw.lib.js relating to countdowns and count-ups, namely,
`countdown (a, b, c, d, e)` which displays a countdown/count-up with #w #d #h #m #s, #d #h #m #s or #s.

## Countdown and Count-up mode
`a` refers to the identifier of the element in which you want it displayed.<br>
`b` refers to the time you want it to count down/up to. This defaults to January 1, 2021. Format for this is the ISO 8601 date format.<br>
`c` refers to the mode which this function is in. Use `uf` for count-up, and `dt` for countdown. Defaults to `dt`<br>
`d` refers to the unit of time used. Use `d` for decimal/metric time, and use `n` for normal time. Defaults to `n`.<br>
`e` refers to whether the display format is #w #d #h #m #s (for which you use `w`), #d #h #m #s (for which you use `d`) and #s (for which you use `s`). Defaults to `w`.


So, for example, doing `countdown("A", "2000-01-01T00:00+00:00", "uf", "d", "d")` would create a count-up from 1 January, 2000, at 12am, with timezone being Universal Time Coordinated (UTC), in decimal time, in the element which has the ID of `A`, with the format of #w #d #h #m #s.