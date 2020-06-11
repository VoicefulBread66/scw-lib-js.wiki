# Countdowns and Count-ups in scw.lib.js
There are 3 functions in scw.lib.js relating to countdowns and count-ups, namely,
`countdown (a, b, c, d)` which displays a countdown/count-up with #w #d #h #m #s,
`cdww(a, b, c, d)` which displays a countdown/count-up with #d #h #m #s, and
`countdown_sec(a, b, c, d)` which displays a countdown/count-up with #s.

The syntax for all of them is the same.<br>
`a` refers to the identifier of the element in which you want it displayed.<br>
`b` refers to the time you want it to count down/up to. This defaults to January 1, 2021. Format for this is the ISO 8601 date format.<br>
`c` refers to the mode which this function is in. Use `uf` for count-up, and `dt` for countdown. Defaults to `dt`<br>
`d` refers to the unit of time used. Use `d` for decimal/metric time, and use `n` for normal time. Defaults to `n`.<br>

So, for example, doing `cdww("A", "2000-01-01T00:00+00:00", "uf", "d")` would create a count-up from 1 January, 2000, at 12am, with timezone being Universal Time Coordinated (UTC), in decimal time, in the element which has the ID of `A`.