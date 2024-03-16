# Description
Set of dictionaries that can help mapping phrases to other values. Dictionaries are Immutable and are using `IgnoreCase` strategy.

# Usage Example
```
string myNumberString = "one"; // CaseInsensitive, "one" is the same as "ONE" and "oNe"
int value = UsefulDictionaries.Numbers[myNumberString];
```

# Exceptions
As solution is based on built in `ReadOnlyDictionary<TKey, TValue`, expect the same behaviour - remember to check if given key exists using `.ContainsKey()` method.

# Plans for the future
* Maybe give user possibility to add items to dictionaries in a runtime?
