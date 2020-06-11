# Random code generators in scw.lib.js
**Important information: There was an issue with the 3 with the same syntax in v3.2.0 after a change was made. The change has been rolled back in v3.2.1-hotfix.**<br>

There are 4 random code generators in scw.lib.js.<br>
## The 3 with the same syntax as each other
3 of them, namely `hex16(a)`, `hex64_16(a)` and `pswgen(a)` have the same syntax. However, their functionalities slightly differ.<br>
`hex16(a)` is for generating 16 character long hexadecimal codes,<br>
`hex64_16(a)` is for generating 16 character long 64-bit codes, and finally,<br>
`pswgen(a)` is for generating 16 character long random passwords, with 12 random letters (each letter can be either lowercase or uppercase), 2 random special characters (i.e. !, @, #, etc.), and 2 random numbers.

In all of these, `a` refers to the id of the element in which you want it displayed.

So, for example, `hex16("A")` would create a 16 digit long hexadecimal code in the element which has the id of `A`.
## Random number generator
**Note: `gen_no(a, b, c)` was only added in v3.2.0**<br>
The `gen_no(a, b, c)` function is unique from the others as it has a different syntax.

`a` refers to the same thing as it does in the 3 with the same syntax,<br>
`b` refers to the minimum number (defaults to 0), and<br>
`c` refers to the maximum number (defaults to 1000).<br>

So, for example, `gen_no("A", 0, 10000)` would generate a number between 0 and 10000 and display the result in the element of id `A`.