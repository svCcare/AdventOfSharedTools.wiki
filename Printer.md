# Description
Contains useful methods to print messages to console.

# Usage Example
```
Printer.PrintResult(125125);
// prints "Result: 125125" to console

Printer.PrintResults(125125, 125082915, 4, 16);
// prints "Result: 125125 | Solved in: 4ms" to console
// prints "Result: 125082915 | Solved in: 16ms" to console
```

# Parameters
`string path` - Resource path, by default it is set to "input.txt"

# Methods
`public string ReadAll()`

Reads entire resource and assigns output to a string variable.

`public string ReadLines()`

Reads entire resource and assigns output to a array of strings - each representing seperate line from a resource.

# Exceptions
Uses methods from System.IO.File so all exceptions are described in Microsoft documentation. Read More [here](https://learn.microsoft.com/en-us/dotnet/api/system.io.file.readalltext?view=net-8.0).
