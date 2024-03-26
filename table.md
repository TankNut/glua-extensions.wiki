Extension functions for the [table] library.

| Table of Contents |
| --- |
[table.Map()](#tablemap)
[table.Filter()](#tablefilter)
[table.FilterSequential()](#tablefiltersequential)
[table.Lookup()](#tablelookup)

## table.Map()
```c#
[SHARED]
table = table.Map(table tab, function callback)
```
### Description
Returns a new table populated with the result of calling `callback` for each key-value pair.

### Arguments
1. **[table] tab**<br>The table to map.
2. **[function] callback:** `any = callback(any value, any key)`<br>The callback to call for each key-value pair.

## table.Filter()
```c#
[SHARED]
table = table.Filter(table tab, function callback)
```
### Description
Returns a new table populated with the values that passed the filter function.

Preserves table keys.

### Arguments
1. **[table] tab**<br>The table to map.
2. **[function] callback:** `bool = callback(any value, any key)`<br>The callback to call for each key-value pair.

## table.FilterSequential()
```c#
[SHARED]
table = table.FilterSequential(table tab, function callback)
```
### Description
Returns a new table populated with the values that passed the filter function.

Does not preserve table keys, but instead returns a sequential table.

### Arguments
1. **[table] tab**<br>The table to map.
2. **[function] callback:** `bool = callback(any value, any key)`<br>The callback to call for each key-value pair.

## table.Lookup()
```c#
[SHARED]
table = table.FilterSequential(table tab, function callback)
```
### Description
Returns a new table containing all of the values mapped to keys with their value set to true.

### Arguments
1. **[table] tab**<br>The table to create a lookup for.

#### Example
Uses a lookup table to check whether a value is a [bool] or [string].
```lua
local lookup = table.Lookup({TYPE_BOOL, TYPE_STRING})

function IsBoolOrString(value)
	return tobool(lookup[value])
end

print(IsBoolOrString(true)) -- true
```

<!-- Realms -->
[Client]: https://wiki.facepunch.com/gmod/States#client
[Server]: https://wiki.facepunch.com/gmod/States#client
[Shared]: https://wiki.facepunch.com/gmod/States#other

<!-- Types -->
[bool]: https://wiki.facepunch.com/gmod/boolean
[number]: https://wiki.facepunch.com/gmod/number
[string]: https://wiki.facepunch.com/gmod/string
[table]: https://wiki.facepunch.com/gmod/table
[function]:https://wiki.facepunch.com/gmod/function
[Entity]: https://wiki.facepunch.com/gmod/entity