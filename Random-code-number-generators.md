# Random code/number generators in scw.lib.js
**Important information: 3 functions previously in this article have been merged into one. This article shows the new syntax. However, the old syntax still works.**<br>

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