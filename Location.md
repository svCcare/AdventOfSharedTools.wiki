# Description
Location is a `record struct` storing X and Y values representing location on XY axis. Useful when trying to find yourself over XY coordinate maps.

# Usage Example
```
var location = new Location(2, 4);
location.Jump(5, 7);
location.Move(2, Direction.Up);
// location.X = 5, location.Y = 9
```

# Constructors
| Signature  | Description |
| ------------- | ------------- |
| `Location()` | Initializes a new instance of the Location.  |
| `Location(int X, int Y)`  | Initializes a new instance of the Location with specified X and Y coordinates.  |


# Properties
| Type | Name | Description |
| ---- | ------------- | ------------- |
| int  | `X` | X Coordinate  |
| int  | `Y` | Y Coordinate  |

# Methods
### Move(int value, Direction direction)
Moves given amount of steps in specified direction.

### Parameters
| Type | Name | Description |
| ---- | ------------- | ------------- |
| int  | `value` | How many steps should be taken.  |
| Direction | `direction` | In what direction should steps be taken.  |

### Returns
`void`

### Exceptions
| Name | Description |
| ------------- | ------------- |
| `ArgumentException` | When method is called with negative value of parameter `value` |

***

### Jump(int x, int y)
Jumps directly into given position.

### Parameters
| Type | Name | Description |
| ---- | ------------- | ------------- |
| int  | `x` | New X Coordinate.  |
| int  | `y` | New Y Coordinate.  |

### Returns
`void`

### Exceptions
None.


# Plans for the future
* Take care of object Immutability. Link to [Issue](https://github.com/svCcare/AdventOfSharedTools/issues/35)
* Introduce boundaries of XY map, so Move/Jump methods will throw exception (or handle it as needed)
* Support larger data types. Link to [Issue ](https://github.com/svCcare/AdventOfSharedTools/issues/34)