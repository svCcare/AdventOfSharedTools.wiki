# Description
`Static class` that contains useful methods to print messages to console.

# Usage Example
```
Printer.PrintResult(125125);
// prints "Result: 125125" to console

Printer.PrintResults(125125, 125082915, 4, 16);
// prints "Result: 125125 | Solved in: 4ms" to console
// prints "Result: 125082915 | Solved in: 16ms" to console
```

# Methods
### PrintResult(int result)
Prints single line containing information about result of a challenge.

### Parameters
| Type | Name | Description |
| ---- | ------------- | ------------- |
| int  | `result` | Result value to be printed |

### Returns
`void`

***

### PrintResults(int resultPartOne = 0, int resultPartTwo = 0)
Prints lines containing information about result of both parts.

### Parameters
| Type | Name | Description |
| ---- | ------------- | ------------- |
| int  | `resultPartOne` | Result for part 1 of a challenge.  |
| int  | `resultPartTwo` | Result for part 2 of a challenge.  |

### Returns
`void`

***

### PrintResults(int resultPartOne = 0, int resultPartTwo = 0, int timeElapsedPartOne = 0, int timeElapsedPartTwo = 0)
Prints lines containing information about result of both parts.

### Parameters
| Type | Name | Description |
| ---- | ------------- | ------------- |
| int  | `resultPartOne` | Result for part 1 of a challenge.  |
| int  | `resultPartTwo` | Result for part 2 of a challenge.  |
| int  | `timeElapsedPartOne` | Time elapsed for part 1 of a challenge.  |
| int  | `timeElapsedPartTwo ` | Time elapsed for part 2 of a challenge.  |

### Returns
`void`

