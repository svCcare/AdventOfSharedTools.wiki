### WithIndex extension method
Allows Foreach iteration with access to current item index. Uses tuple object (T item, int index)

### Usage
```
foreach (var (item, index) in collection.WithIndex())
{
    Debug.WriteLine($"{index}: {item}");
}
```

### Parameters
This method extends IEnumerable<T> objects - `this IEnumerable<T> source`

### Returns
`IEnumerable<(T item, int index)>`

### Exceptions
`ArgumentNullException` - in case when called on null source
