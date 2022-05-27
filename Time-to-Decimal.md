# Time to Decimal in scw.lib.js
**Note: A bug in this function has been fixed in v3.5.1**
There is 1 function for converting current time to decimal/metric time: `time2dec(a, b, c)`
`time2dec(a,b)` outputs the current time, but in decimal/metric time form.
`a` is the id of the element in which the result would display.<br>
`b` is the time zone. Format is in hours. Put `"default"` for your current time zone. Leaving `b` blank would have the same effect as putting `"default"`.<br>
`c` is the time you want to convert to decimal/metric time. Format is ISO 8601 format. If you do not put anything in the `c` tag, it will convert the current time to decimal/metric time every second.<br>

So, for example, you can do `time2dec("A", "default", "2000-01-01T00:00+00:00"), which would convert 1 January, 2000 at 12am, in UTC, to decimal time, in your local timezone.

You could also do `time2dec("A", "default")`, which would convert the current time in your local timezone to decimal time.

# Time to Decimal in scw-custom.lib.js
The element used for this is `<scw-time2dec>`. It has to be closed with `</scw-time2dec>`.<br>
The `timezone` attribute (in hours from UTC) affects the time zone that will be used. Defaults to the local time zone.<br>
The `time` attribute affects the time which will be converted to decimal time. If left blank, the current time would be converted every second.<br><br>
Example: `<scw-time2dec timezone=6 time="2022-01-01T00:00"></scw-time2dec>`