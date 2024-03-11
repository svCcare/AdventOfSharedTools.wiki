### Definition
Obtains max element of a sequence, while removing it from original collection.
This method extends IList<T> objects where object T implements interfaces allowing Compiler to compare object with another of the same type 

`(this IList<T> source) where T : struct, IComparable, IFormattable, IConvertible, IComparable<T>, IEquatable<T>`

### Parameters
`source` IList\<T>

A sequence containing elements from which Max value needs to be popped out.

### Returns
`T`

Single Max value from a collection. In case of 2 identical values, first one is popped out.

### Exceptions
`InvalidOperationException`

The exception that is thrown when a method call is invalid for the object's current state.

`ArgumentNullException`

Source is null.

`NotSupportedException`

Source is immutable.

### Examples
```
var ints = new List<int> { 1, 2, 3 };
var maxValue = ints.Max();
// maxValue == 3
// ints == { 1, 2 }
```
