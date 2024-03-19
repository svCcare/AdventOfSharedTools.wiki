# Description
Contains method to calculate hand in a poker game.

# Usage Example
```
var setOfCards = [
   new(CardType.Queen, CardShape.Heart), 
new(CardType.Queen, CardShape.Heart), 
new(CardType.Queen, CardShape.Heart), 
new(CardType.Queen, CardShape.Heart), 
];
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
Uses methods from System.IO.File so all exceptions are described in Microsoft documentation
https://learn.microsoft.com/en-us/dotnet/api/system.io.file.readalltext?view=net-8.0