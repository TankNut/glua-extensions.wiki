Extension functions for the [IMesh](https://wiki.facepunch.com/gmod/IMesh) metatable.

| Table of Contents |
| --- |
[IMesh:BuildCylinder()](#imeshbuildcylinder)

## IMesh:BuildCylinder()
```c
[CLIENT]
primitive.Cylinder(IMesh mesh = nil, number height, number radius1, number radius2, number steps, Color color = color_white)
```
### Description
Builds this IMesh with data from [primitive.Cylinder()](https://github.com/TankNut/glua-extensions/wiki/primitive#primitivecylinder).

### Arguments
2. **[number] height**<br>The height of the cylinder. A negative value will make the cylinder render inside out.
3. **[number] radius1**<br>The radius of the bottom face of the cylinder. A value of 0 removes the face entirely.
4. **[number] radius2**<br>The radius of the top face of the cylinder. A value of 0 removes the face entirely.
5. **[number] steps**<br>The amount of steps. This controls the quality of the cylinder. Higher values will lower performance significantly.
6. **[Color] color**<br>The color used to draw the cylinder.

<!-- Types -->
[bool]: https://wiki.facepunch.com/gmod/boolean
[number]: https://wiki.facepunch.com/gmod/number
[string]: https://wiki.facepunch.com/gmod/string
[table]: https://wiki.facepunch.com/gmod/table
[function]:https://wiki.facepunch.com/gmod/function
[Entity]: https://wiki.facepunch.com/gmod/entity
[IMesh]: https://github.com/TankNut/glua-extensions/wiki/IMesh
[Color]: https://wiki.facepunch.com/gmod/Color
[Vector]: https://wiki.facepunch.com/gmod/Vector