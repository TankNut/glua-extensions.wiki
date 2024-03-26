Extensions for the [table] library.

## Functions
| Realm | Returns | Function | Description |
| --- | --- | --- | --- |
| [shared] | [table] | table.Map([table]&nbsp;tab, [function]&nbsp;callback) | Returns a table populated with the result of calling `callback(value, key)` on each key-value pair.
| [shared] | [table] | table.Filter([table]&nbsp;tab, [function]&nbsp;callback) | Returns a table populated with the values of keys that `callback(value, key)` returns a truthy value for.<br><br>Preserves table keys.
| [shared] | [table] | table.FilterSequential([table]&nbsp;tab, [function]&nbsp;callback) | Returns a table populated with the values of keys that `callback(value, key)` returns a truthy value for.<br><br>Does not preserve table keys, but always returns a sequential table.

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