# Description
Contains methods to read text from a file. By default, it is looking for "input.txt" file.

# Usage Example
```
var fileReader = new FileReader();
var input = fileReader.ReadAll();

var customFileReader = new FileReader("myCustomFile.txt");
var lines = fileReader.ReadLines();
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
