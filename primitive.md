A library that leverages [mesh](https://wiki.facepunch.com/gmod/mesh) functions to create primitive 3D shapes. Functions here usually have counterparts in the render library and [IMesh] metatable.

| Table of Contents |
| --- |
[primitive.Cylinder()](#primitivecylinder)

## primitive.Cylinder()
```c
[CLIENT]
primitive.Cylinder(IMesh mesh = nil, number height, number radius1, number radius2, number steps, Color color = color_white)
```
### Description
Generates a capped [right circular cylinder](https://en.wikipedia.org/wiki/Right_circular_cylinder) or cone depending on the arguments passed.

### Arguments
1. **[IMesh] mesh**<br>The mesh to write to. Can be omitted if you're drawing a dynamic mesh.
2. **[number] height**<br>The height of the cylinder. A negative value will make the cylinder render inside out.
3. **[number] radius1**<br>The radius of the bottom face of the cylinder. A value of 0 removes the face entirely.
4. **[number] radius2**<br>The radius of the top face of the cylinder. A value of 0 removes the face entirely.
5. **[number] steps**<br>The amount of steps. This controls the quality of the cylinder. Higher values will lower performance significantly.
6. **[Color] color**<br>The color used to draw the cylinder.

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
[IMesh]: https://github.com/TankNut/glua-extensions/wiki/IMesh
[Color]: https://wiki.facepunch.com/gmod/Color