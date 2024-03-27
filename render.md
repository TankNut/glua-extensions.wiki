Extension functions for the [render](https://wiki.facepunch.com/gmod/render) library.

| Table of Contents |
| --- |
[render.DrawCylinder()](#renderdrawcylinder)

## render.DrawCylinder()
```c
[SHARED]
render.DrawCylinder(Vector pos, Angle ang, number height, number radius1, number radius2, number steps, Color color = color_white)
```
### Description
Draws a cylinder at a specified point using [primitive.Cylinder](https://github.com/TankNut/glua-extensions/wiki/primitive#primitivecylinder).

### Arguments
1. **[Vector] pos**<br>The position to draw the cylinder at.
2. **[Angle] ang**<br>The angle to draw the cylinder at.
3. **[number] height**<br>The height of the cylinder. A negative value will make it cylinder render inside out.
4. **[number] radius1**<br>The radius of the bottom face of the cylinder. A value of 0 removes the face entirely.
5. **[number] radius2**<br>The radius of the top face of the cylinder. A value of 0 removes the face entirely.
6. **[number] steps**<br>The amount of steps. This controls the quality of the cylinder. Higher values will lower performance significantly.
7. **[Color] color**<br>The color used to draw the cylinder.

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
[Angle]: https://wiki.facepunch.com/gmod/Angle