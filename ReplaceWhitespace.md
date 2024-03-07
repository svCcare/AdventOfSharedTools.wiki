### Definition
Used to replace each occurance of a whitespace with given string. If replacement is not given, whitespaces are removed.

This method extends string objects - `this string input`

### Parameters
`input` string

A string to modify.

`replacement` string

All whitespaces will be transformed into this parameter.

### Returns
`string`

New string object created from the source with whitespaces replaced with a parameter `replacement`.

### Exceptions
`ArgumentNullException`

Source is null

`RegexMatchTimeoutException`

Regex replace operation took too much time.

### Examples
```
string input = "1 2 3";
input = input.ReplaceWhitespace();

string input = "1 2 3";
input = input.ReplaceWhitespace("...");
```
