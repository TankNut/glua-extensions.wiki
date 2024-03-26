A library that leverages [mesh](https://wiki.facepunch.com/gmod/mesh) functions to create primitive 3D shapes. Functions here usually have counterparts in the render library and IMesh metatable.

| Table of Contents |
| --- |

## primitive.Cylinder()
```c
[CLIENT]
primitive.Cylinder(IMesh mesh = nil, number height, number radius1, number radius2, number steps, color = color_white)
```
### Description
Returns a new table populated with the result of calling `callback` for each key-value pair.

### Arguments
1. **[table] tab**<br>The table to map.
2. **[function] callback:** `any = callback(any value, any key)`<br>The callback to call for each key-value pair.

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
[IMesh]: https://wiki.facepunch.com/gmod/IMesh