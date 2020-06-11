# Time to Decimal in scw.lib.js
There are 2 functions for converting current time to decimal/metric time:<br> `time2dec(a, b)` and `time2dec_c(a,b,c)`
## `time2dec(a,b)`
`time2dec(a,b)` outputs the current time, but in decimal/metric time form.
`a` is the id of the element in which the result would display.<br>
`b` is the time zone. Format is in hours. Put `"default` for your current time zone. Leaving `b` blank would have the same effect as putting `"default"`."<br>
So for example, `time2dec("A", 0)` would convert the current time in Universal Time Coordinated (UTC) to decimal/metric time. If, for example, you have a timezone of +04:30, you can do something like `time2dec("A", 4.5).
## `time2dec_c(a,b,c)`
`time2dec_c(a,b,c)` is the same as `time2dec(a,b)` except that it does not convert current time into decimal/metric time. It converts a **set** time to decimal/metric time instead.<br>
What to put inside of the `a` and `b` parameters is the same as `time2dec(a,b)`.
However, there is a third `c` parameter, without which the function would fail.<br>
`c` is the time you want to convert to decimal/metric time. Format is ISO 8601 format.<br>

So, for example, you can do `time2dec_c("A", "default", "2000-01-01T00:00+00:00"), which would convert 1 January, 2000 at 12am, in UTC, to decimal time, in your local timezone.