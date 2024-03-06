### Definition
Extension method. Allows Foreach iteration with access to current item index. Uses tuple object (T item, int index)

### Parameters
`source` IEnumerable<T>

This method extends IEnumerable<T> objects - `this IEnumerable<T> source`

### Returns
`IEnumerable<(T item, int index)>`

### Exceptions
`ArgumentNullException` - source is null

### Examples
```
foreach (var (item, index) in collection.WithIndex())
{
    Debug.WriteLine($"{index}: {item}");
}
```
