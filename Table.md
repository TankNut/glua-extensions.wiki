Extension functions for the [table] library.

## Functions
| Realm | Returns | Function | Description |
| --- | --- | --- | --- | 
| [shared] | [table] | table.Map([table]&nbsp;tab, [function]&nbsp;callback) | Returns a new table populated with the result of calling `callback(value, key)` on each key-value pair.
| [shared] | [table] | table.Filter([table]&nbsp;tab, [function]&nbsp;callback) | Returns a new table populated with the values of keys that `callback(value, key)` returns a truthy value for while preserving table keys.
| [shared] | [table] | table.FilterSequential([table]&nbsp;tab, [function]&nbsp;callback) | Returns a new table populated with the values of keys that `callback(value, key)` returns a truthy value for as a sequential table.
| [shared] | [table] | table.Lookup([table]&nbsp;tab) | Returns a new table containing all of the values mapped to keys with their value set to `true`.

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