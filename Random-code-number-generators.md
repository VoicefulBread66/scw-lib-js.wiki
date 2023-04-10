# Random code/number generators in scw.lib.js
**Important information: 3 functions previously in this article were merged into one function in v3.3.0. This article shows the new syntax. However, the old syntax still works.**<br>

There is 1 random code generator function, and 1 random number generator function.<br>
## Random code generator
**Note: The `"yt"` generator was only added in v3.4.0**<br>
The random code generator function is `generate(a, b)`.<br>
**Parameters**:
- `a` refers to the element you want to run the program in
- `b` refers to the type of random code generator. Use `"16_16"` for 16-digit long hexadecimal, `"64_16"` for 16-digit long base64, `"yt"` for 11-digit long base64 using YouTube's base64 characters and `"psw"` for 16-digit long password generator. Defaults to `"16_16"`

So, for example, `generate("A", "16_16")` would create a 16 digit long hexadecimal code in the element which has the id of `A`.
## Random number generator
**Note: `gen_no(a, b, c)` was only added in v3.2.0**<br>
The `gen_no(a, b, c)` function is unique from the others as it has a different syntax.

`a` refers to the same thing as it does in `generate(a, b)`,<br>
`b` refers to the minimum number (defaults to 0), and<br>
`c` refers to the maximum number (defaults to 1000).<br>

So, for example, `gen_no("A", 0, 10000)` would generate a number between 0 and 10000 and display the result in the element of id `A`.

# Random code/number generator in scw-custom.lib.js
The custom element used for this is `<scw-generate>`. It has to be closed with `</scw-generate>`. Functionality is the same as the relevant functions  in scw.lib.js, however, the `gen_no(a, b, c)` and `generate(a, b)` functions in scw.lib.js are merged into one element.

## Random code generator
To specify the mode, use the `mode` attribute. (defaults to `16_16`)
- `mode="16_16"` generates a 16-digit long hexadecimal code
- `mode="64_16"` generates a 64-digit long base64 code
- `mode="psw"` generates a 16-digit long password
- `mode="yt"` generates a random YT video ID. Note that most of these will not work as most of the possible video IDs have not yet been used.

Adding the `button` attribute would add a button to the element to randomly generate another code.<br>
The `button-text` attribute affects the text shown on the button. It defaults to `Generate!`<br>
Adding the `line-break` attribute would put a `<br>` element in between the randomly generated element and the button.<br><br>
Example: `<scw-generate mode="16_16" button line-break button-text="Generate a code"></scw-generate>`

## Random number generator
To use this mode, set the `mode` attribute to `number`.<br>
The `min` attribute affects the minimum value of the random number generator. Defaults to `0`.<br>
The `max` attribute affects the maximum value of the random number generator. Defaults to `1000`.<br>
All other attributes in the random code generator can be used in the random number generator.<br><br>
Example: `<scw-generate mode="number" min=0 max=1000 button line-break button-text="Generate a code"></scw-generate>`