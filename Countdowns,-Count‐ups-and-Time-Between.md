# scw.lib.js
**Important information: The syntax was changed in v3.3.0 and v3.5.0, however backwards compatibility is maintained (read: the old syntax still works). This article shows the current syntax.**

Countdowns, Count-ups and Time Between in scw.lib.js are handled by the
`countdown (a, b, c, d, e, f, g, h, i)` function which displays a countdown/count-up, or the time between two fixed times.

## Countdown and Count-up modes
**Note: The `f` parameter was added only in v3.4.0. Some functionality was added to the `e` parameter in v3.4.0 and v3.8.0.**

These modes provide a way to calculate the difference between the current time and a specified time.

`a` refers to the identifier of the element in which you want it displayed.<br>
`b` refers to the time you want it to count down/up to. This defaults to January 1 of the year after the current year if `c` is set to `"dt"`, and January 1 of the current year if `c` is set to `"uf"`. Format for this is the ISO 8601 date format. Please use UTC time as this function uses a timezone offset, unless the `h` parameter is set to `false` or the `count_down` function is used.<br>
`c` refers to the mode which this function is in. Use `"uf"` for count-up, and `"dt"` for countdown. Defaults to `"dt"`<br>
`d` refers to the unit of time used. Use `"d"` for decimal/metric time, and use `"n"` for normal time. Defaults to `"n"`.<br>
`e` may be expressed as either a string or an array of strings. Defaults to `"w"`.
- `"w"` refers to weeks, `"d"` refers to days, `"h"` refers to hours, `"m"` refers to minutes, and `"s"` refers to seconds.
- If expressed as a string, using any of these would calculate the time difference in that unit of time, in addition to any lower units of time provided. Hence, `"w"` would calculate and display the time difference in weeks, days, hours, minutes and seconds.
- If expressed as an array of strings, including any of these strings in the array would mean that that unit of time would be included in the calculation and display of the time difference. Hence, `["d", "m", "s"]` would calculate and display the time difference in days, minutes, and seconds, omitting hours.

`f` refers to the custom message displayed when the count-up hasn't started or the countdown has ended.<br>

So, for example, doing `countdown("A", "2030-01-01T00:00:00+00:00", "uf", "d", "h", "Hasn't started yet")` would create a count-up from 1 January, 2030, at 12am, in decimal time, in the element which has the ID of `A`, with the format of #h #m #s. Before 1 January 2030 at 12am, its result would be "Hasn't started yet".

## Time Between mode
Time Between mode displays the time between two fixed times, and replaces the old `timebtw(a, b, c, d, e, f)` function. The functionality of the `a`, `d` and `e` tags are the same. However, in Time Between mode,
`b` refers to the time you want to start counting from, in ISO 8601 format.<br>
`c` refers to the time you want to stop counting to, thus getting the time between those two times, also in ISO 8601 format.<br>
`f`'s functionality has been disabled as its result would only display if the wrong syntax was used.<br>

To use Time Between mode, use a `c` value which is a time in ISO 8601 format instead of the usual `"dt"` or `"uf"`. For example, you can use `countdown("A", "2000-01-01T00:00:00+00:00", "2020-01-01T00:00:00+00:00", "d", "d")` to display the time between 1 January, 2000, at 12am, and 1 January, 2020, at 12am, in decimal time, in the element which has the ID of `A`, with the format of #d #h #m #s.
## v3.6.0 features
**The `g` and `h` parameters, along with the `count_down` function allowing users of scw.lib.js to use the `countdown` function without having to use every parameter, did not exist before v3.6.0.**

`g` is a Boolean value (`true` or `false`) controlling whether the timezone offset should be used or not. Defaults to `true` in the `countdown` function, and `false` in the `count_down` function. Is always `true` regardless of user input in Time Between mode.<br>
`h` allows users of scw.lib.js to specify a custom function which will run at the end of the countdown when `c` is equal to `"dt"`, should they choose to do so.<br>
Sample (will only work in v3.6.0 and above):
```html
<!DOCTYPE html>
<html>
<head>
<script src="https://scwco.pages.dev/scripts/scw.lib.min.js"></script>
<script>
function Test() {window.alert("Test.")}
count_down({a:"A", b:"2020-01-01T00:00", f:"Test.", g:false, h:"Test()"})
</script>
</head>
<body>
<span id="A"></span>
</body>
</html>
```
## Customized displays
**Note: This will not work in versions of scw.lib.js prior to v3.7.0**

The default format for the countdown/count-up/time between display while active, assuming `e` is equal to `"w"`, is `#w #d #h #m #s`. The `i` parameter allows users to customize this, turning it into the form `[a]#[w]#[d]#[h]#[m]#[s]` if used. `i` is an Object with 6 optional parameters, all of which should be strings, and would be displayed using `document.getElementById(a).innerHTML`.

`a` defaults to an empty string, and is displayed before the other countdown text.<br>
`w` defaults to `"w "`, and is only displayed if `e` is a string equal to or an array that includes `"w"`.<br>
`d` defaults to `"d "`, and is only displayed if `e` is equal to `"w"` or `"d"`, or an array that includes `"d"`.<br>
`h` defaults to `"h "`, and is only displayed if `e` is equal to `"w"`, `"d"` or `"h"`, or an array that includes `"h"`.<br>
`m` defaults to `"m "`, and is only displayed if `e` is not equal to `"s"`, or is an array that includes `"m"`.<br>
`s` defaults to `"s"`, and is displayed if `e` is a string, or is an array that includes `"s"`.

For example, `count_down({a: "A", b: "2023-01-01T00:00Z", c:"2023-01-02T05:04:03Z", e: "d", i: {a:"Time Between:", d: "days"}})` would display `Time Between:1days5h 4m 3s`. You can also add HTML elements between the respective components of the display. `count_down({a: "A", b: "2023-01-01T00:00Z", c:"2023-01-02T05:04:03Z", e: "d", i: {a:'Time Between:<span class="class1">', d: "days</span>"}})` would place `1days` in a `<span>` element with the class `class1`, which can then be styled using CSS.

# scw-custom.lib.js
Countdowns, Count-ups and Time Between in scw-custom.lib.js are handled by the `<scw-countdown>` custom element. It is has to be closed with `</scw-countdown>`. Functionality is very similar to the equivalent function in scw.lib.js, with the notable difference that there is no timezone offset in the scw-custom.lib.js version.

## Countdown and Count-up modes
**Note: The `end-function` attribute was only added in v1.1.0. Some functionality was added to the `display` attribute in v1.3.0.**

To specify the time you want to count-up or countdown to, use the `time` attribute. This defaults to January 1 of the year after the current year in countdown mode, and January 1 of the current year in count-up mode.<br>
Countdown mode is the default mode. If you want to use count-up mode, add the attribute `mode="uf"` to the element.<br>
To use decimal time, add the attribute `decimal` to the element.<br>
The `display` attribute affects what units of time the countdown or count-up will be displayed in, and can be expressed either as a string or an array of strings. It defaults to `"w"`.
- `"w"` refers to weeks, `"d"` refers to days, `"h"` refers to hours, `"m"` refers to minutes, and `"s"` refers to seconds.
- If expressed as a string, using any of these would calculate the time difference in that unit of time, in addition to any lower units of time provided. Hence, `display="w"` would calculate and display the time difference in weeks, days, hours, minutes and seconds.
- If expressed as an array of strings, including any of these strings in the array would mean that that unit of time would be included in the calculation and display of the time difference. Hence, `display="['d', 'm', 's']"` would calculate and display the time difference in days, minutes, and seconds, omitting hours.

The `message` attribute affects what text will be displayed when the countdown is over/count-up has not started yet.<br>
The `end-function` attribute allows users of scw-custom.lib.js to run a custom function at the end of the countdown if `mode="dt"`, should they choose to do so.<br><br>
Sample:
```html
<!DOCTYPE html>
<html>
<head>
<script src="https://scwco.pages.dev/scripts/scw-custom.lib.min.js"></script>
<script>
function TestA() {alert("This is a test.")}
</script>
</head>
<body>
<scw-countdown mode="uf" time="2030-01-01T00:00" decimal display="d" message="Hasn't started yet"></scw-countdown>
<scw-countdown mode="dt" time="2020-01-01T00:00" end-function="TestA()"></scw-countdown>
</body>
</html>
```

## Time Between mode
The Time Between mode in `<scw-countdown>` can be used by setting the attribute `mode` to `tb`.<br>
The earlier time can be specified by using the `start` attribute, which defaults to January 1 of the current year.<br>
The later time can be specified by using the `end` attribute, which defaults to January 1 of the year after the current year.<br>
The `time` and `message` attributes do not work with the Time Between mode, but all the other attributes in Countdown and Count-up mode work in Time Between mode.<br><br>
Example: `<scw-countdown mode="tb" start="2023-01-01T00:00" end="2024-01-01T00:00" decimal display="d"></scw-countdown>`

## Customized displays
**Note: This will not work in versions of scw-custom.lib.js prior to v1.2.0**

The default format for the countdown/count-up/time between display while active, assuming `e` is equal to `"w"`, is `#w #d #h #m #s`. The `disp-a`, `disp-w`, `disp-d`, `disp-h`, `disp-m` and `disp-s` attributes allows users to customize this, turning it into the form `[a]#[w]#[d]#[h]#[m]#[s]`, where for example the `disp-a` attribute would set the value of `[a]`, and would be displayed using HTML.

`a` defaults to an empty string, and is displayed before the other countdown text.<br>
`w` defaults to `"w "`, and is only displayed if `e` is a string equal to or an array that includes `"w"`.<br>
`d` defaults to `"d "`, and is only displayed if `e` is equal to `"w"` or `"d"`, or an array that includes `"d"`.<br>
`h` defaults to `"h "`, and is only displayed if `e` is equal to `"w"`, `"d"` or `"h"`, or an array that includes `"h"`.<br>
`m` defaults to `"m "`, and is only displayed if `e` is not equal to `"s"`, or is an array that includes `"m"`.<br>
`s` defaults to `"s"`, and is displayed if `e` is a string, or is an array that includes `"s"`.

For example, `<scw-countdown mode="tb" start="2023-01-01T00:00Z" end="2023-01-02T05:04:03Z" display="d" disp-a="Time Between:" disp-d="days"}})` would display `Time Between:1days5h 4m 3s`. You can also add HTML elements between the respective components of the display. `<scw-countdown mode="tb" start="2023-01-01T00:00Z" end="2023-01-02T05:04:03Z" display="d" disp-a="Time Between:<span class='class1'>" disp-d="days</span>"}})` would place `1days` in a `<span>` element with the class `class1`, which can then be styled using CSS.