Technically not a library but rather a set of functions that extend the render library and allow you to draw rings that wrap themselves around surrounding geometry.

The reason things are formatted this way is to mimic the [beam](https://wiki.facepunch.com/gmod/render_beams) functions as closely as possible.

| Table of Contents |
| --- |
[render.DrawRing()](#renderdrawring)
[render.StartRings()](#renderstartrings)
[render.AddRing()](#renderaddring)
[render.EndRings()](#renderendrings)
[See Also](#seealso)

## render.DrawRing()
```c
[CLIENT]
render.DrawRing(Vector pos, number radius, number thickness, number steps, Color color = color_white)
```
### Description
Draws a single ring.

### Arguments
1. **[Vector] pos**<br>The position to draw the ring at.
2. **[number] radius**<br>The radius of the ring.
3. **[number] thickness**<br>The thickness of the ring. Positive values extend out past the radius while negative values extend inwards instead.
4. **[number] steps**<br>The number of steps. This controls the quality of the ring itself, higher values will lower performance significantly.
5. **[Color] color**<br>The color used to draw the ring.

## render.StartRings()
```c
[CLIENT]
render.StartRings()
```
### Description
Begins drawing a multi-segment ring. Multi-segment rings are a collection of rings that use a shared border.

## render.AddRing()
```c
[CLIENT]
render.AddRing(Vector pos, number radius, number thickness, number steps)
```
### Description
Adds a ring to a multi-segment ring started by [render.StartRings()](#renderstartrings).

### Arguments
1. **[Vector] pos**<br>The position to draw the ring at.
2. **[number] radius**<br>The radius of the ring.
3. **[number] thickness**<br>The thickness of the ring. Positive values extend out past the radius while negative values extend inwards instead.
4. **[number] steps**<br>The number of steps. This controls the quality of the ring itself, higher values will lower performance significantly.

## render.EndRings()
```c
[CLIENT]
render.EndRings(Color color = color_white)
```
### Description
Finishes a multi-segment ring started with [render.StartRings()](#renderstartrings) and draws it to the screen.

### Arguments
1. **[Color] color**<br>The color used to draw the ring.

## See Also
- [examples/rings_simple.lua](https://github.com/TankNut/glua-extensions/blob/master/examples/rings_simple.lua)
- [examples/rings_soft.lua](https://github.com/TankNut/glua-extensions/blob/master/examples/rings_soft.lua)
- [examples/rings_wallhack.lua](https://github.com/TankNut/glua-extensions/blob/master/examples/rings_wallhack.lua)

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
[Color]: https://wiki.facepunch.com/gmod/Color
[Vector]: https://wiki.facepunch.com/gmod/Vector