### Description
Direction is an `enum` storing four values representing the directions - Up, Down, Left and Right. Useful when navigating over XY coordinate maps.

`DirectionMapper` is a static class that will help mapping characters onto specific direction.

### Usage Example
```
char input = 'N';
Direction direction = DirectionMapper.FromChar(input);
// direction is Direction.Up
```

### Parameters:
`char input`

Character which will be mapped to `Direction` object. 

It does not need to be specifically in lower or upper case - such handler is implement in code.

### Exceptions
`ArgumentException`

For now, Mapper is capable of mapping only fixed amount of characters - the most intuitive ones. For all others, exception is thrown.

### Plans for the future
Implement method that will accept User Defined Map

### Full list of current supported characters to map
```
'U' or 'N' => Direction.Up,

'D' or 'S' => Direction.Down,

'R' or 'E' => Direction.Right,

'L' or 'W' => Direction.Left,
```