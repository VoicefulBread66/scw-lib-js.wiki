# Countdowns and Count-ups in scw.lib.js
**Important information: The syntax was changed in v3.3.0 and v3.5.0, however backwards compatibility is maintained (read: the old syntax still works). This article shows the new syntax.**

There is 1 function in scw.lib.js relating to countdowns and count-ups, namely,
`countdown (a, b, c, d, e, f, g, h)` which displays a countdown/count-up with #w #d #h #m #s, #d #h #m #s or #s.

## Countdown and Count-up modes
**Note: Some functionality to the `e` parameter, along with the entire `f` parameter, did not exist before v3.4.0**

`a` refers to the identifier of the element in which you want it displayed.<br>
`b` refers to the time you want it to count down/up to. This defaults to January 1, 2022. Format for this is the ISO 8601 date format. Please use UTC time as this function uses a timezone offset.<br>
`c` refers to the mode which this function is in. Use `uf` for count-up, and `dt` for countdown. Defaults to `dt`<br>
`d` refers to the unit of time used. Use `d` for decimal/metric time, and use `n` for normal time. Defaults to `n`.<br>
`e` refers to whether the display format is in weeks `w`, days `d`, hours `h`, minutes `m`, or seconds `s`.<br>
`f` refers to the custom message displayed when the count-up hasn't started or the countdown has ended.<br>

So, for example, doing `countdown("A", "2030-01-01T00:00:00+00:00", "uf", "d", "h", "Hasn't started yet")` would create a count-up from 1 January, 2030, at 12am, in decimal time, in the element which has the ID of `A`, with the format of #h #m #s. Before 1 January 2030 at 12am, its result would be "Hasn't started yet".
## Time Between mode
Time Between mode replaces the old timebtw(a, b, c, d, e, f) function. The functionality of the `a`, `d` and `e` tags are the same. However, in Time Between mode,
`b` refers to the time you want to start counting from, in ISO 8601 format.<br>
`c` refers to the time you want to stop counting to, thus getting the time between those two times, also in ISO 8601 format.<br>
`f`'s functionality has been disabled as its result would only display if the wrong syntax was used.<br>

To use Time Between mode, use a `c` value which is a time in ISO 8601 format instead of the usual `"dt"` or `"uf"`. For example, you can use `countdown("A", "2000-01-01T00:00:00+00:00", "2020-01-01T00:00:00+00:00", "d", "d")` to display the time between 1 January, 2000, at 12am, and 1 January, 2020, at 12am, in decimal time, in the element which has the ID of `A`, with the format of #d #h #m #s.
## v3.6.0 features
The `g` and `h` parameters, along with the `count_down` function allowing users of scw.lib.js to use the `countdown` function without having to use every parameter, were added in v3.6.0.<br>

`g` is a boolean value (`true` or `false`) controlling whether the timezone offset should be used or not. Defaults to `true` in the `countdown` function, and `false` in the `count_down` function. Is always `true` regardless of user input in Time Between mode.<br>
`h` allows users of scw.lib.js to specify a custom function which will run at the end of the countdown when `c` is equal to `"dt"`, should they choose to do so.<br>
Sample (will only work in v3.6.0):
```html
<!DOCTYPE html>
<html>
<head>
<script src="https://scwco.cf/scripts/scw.lib.min.js"></script>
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

# Countdowns and Count-ups in scw-custom.lib.js
The custom element used for this is `<scw-countdown>`. It is has to be closed with `</scw-countdown>`. Functionality is very similar to the equivalent function in scw.lib.js, with the very notable difference that there is no timezone offset in the scw-custom.lib.js version.

## Countdown and Count-up modes
**Note: The `end-function` attribute was only added in v1.1.0**

To specify the time you want to count-up or countdown to, use the `time` attribute. This currently defaults to Jan 1, 2023 in countdown mode, and Jan 1, 2022 in count-up mode.<br>
Countdown mode is the default mode. If you want to use count-up mode, add the attribute `mode="uf"` to the element.<br>
To use decimal time, add the attribute `decimal` to the element.<br>
The `display` attribute affects whether the countdown is displayed in weeks `w`, days `d`, hours `h`, minutes `m`, or seconds `w`.<br>
The `message` attribute affects what text will be displayed when the countdown is over/count-up has not started yet.<br>
The `end-function` attribute allows users of scw-custom.lib.js to run a custom function at the end of the countdown if `mode="dt"`, should they choose to do so.<br><br>
Sample:
```html
<!DOCTYPE html>
<html>
<head>
<script src="https://scwco.cf/scripts/scw-custom.lib.min.js"></script>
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
The earlier time can be specified by using the `start` attribute.<br>
The later time can be specified by using the `end` attribute.<br>
The `time` and `message` attributes do not work with the Time Between mode, but all the other attributes in Countdown and Count-up mode work in Time Between mode.<br><br>
Example: `<scw-countdown mode="tb" start="2023-01-01T00:00" end="2024-01-01T00:00" decimal display="d"></scw-countdown>`