### Definition
Allows Foreach iteration with access to current item index. Uses tuple object (T item, int index).
This method extends IEnumerable<T> objects - `this IEnumerable<T> source`

### Parameters
`source` IEnumerable\<T>

A sequence that contains elements to iterate over with provided index.

### Returns
`IEnumerable<(T item, int index)>`

Tuple containing item and its index from collection.

### Exceptions
`ArgumentNullException`

Source is null

### Examples
```
foreach (var (item, index) in collection.WithIndex())
{
    Debug.WriteLine($"{index}: {item}");
}
```
