A library for converting quantities between different units.

## unit.Convert()
```c#
[SHARED]
number = unit.Convert(UnitData data, number value, string fromUnit, string toUnit)
```
### Description
Converts the passed value from one unit to another based on the supplied [UnitData].

### Arguments
1. **[UnitData] data**<br>The data source to use for the conversion.
2. **[number] value**<br>The value to convert.
3. **[string] fromUnit**<br>The unit to convert the value from.
4. **[string] toUnit**<br>The unit to convert the value to.

## Functions
Unit formats are **not** case-sensitive.
| Realm | Returns | Function | Description |
| --- | --- | --- | --- |
| [shared] | [number] | unit.Convert([UnitData]&nbsp;data, [number]&nbsp;value, [string]&nbsp;from, [string]&nbsp;to) | Converts `value` from unit `from` to `to` based on the data passed in `data`.
| [shared] | [number] | unit.Length([number]&nbsp;value, [string]&nbsp;from, [string]&nbsp;to) | Converts `value` between two [length] units.
| [shared] | [number] | unit.Mass([number]&nbsp;value, [string]&nbsp;from, [string]&nbsp;to) | Converts `value` between two [mass] units.
| [shared] | [number] | unit.Temperature([number]&nbsp;value, [string]&nbsp;from, [string]&nbsp;to) | Converts `value` between two [temperature] units.
| [shared] | [number] | unit.Time([number]&nbsp;value, [string]&nbsp;from, [string]&nbsp;to) | Converts `value` between two [time] units.

## UnitData
A [table] with the following structure: (Note: Keys should be **lowercase** only!)
```lua
local data = {
    ["unit"] = 1, -- Direct
    ["unit2"] = { -- Callbacks
        From = function(value) return value + 1 end,
        To = function(value) return value - 1 end
    }
}
```

For direct conversion, numbers are first multiplied by the unit's value to standardize them and then divided by the other unit's value to translate them to the new unit. For callbacks the corresponding callback function is called.

## Units
Conversions for source related units are sourced from [Valve Developer Community](https://developer.valvesoftware.com/wiki/Dimensions_(Half-Life_2_and_Counter-Strike:_Source)).

### Length
| Specifier | Unit | Notes |
| --- | --- | --- |
| `u` | World scale unit | `1 ft = 16 u`
| `su` | Skybox scale unit | `1 ft = 1 su`
| `cu` | Character scale unit | `1 ft = 12 cu`
| `mm` | Milimeters |
| `cm` | Centimeters |
| `m` | Meters |
| `km` | Kilometers |
| `in` | Inches |
| `ft` | Feet |
| `yd` | Yards |
| `mi` | Miles |
| `nmi` | Nautical Miles |

### Mass
| Specifier | Unit |
| --- | --- |
| `mg` | Miligrams |
| `g` | Grams |
| `kg` | Kilograms |
| `t` | Metric Tons |
| `lb` | Pounds |

### Temperature
| Specifier | Unit |
| --- | --- |
| `c` | Celsius |
| `k` | Kelvin |
| `f` | Fahrenheit |

### Time
| Specifier | Unit | Notes |
| --- | --- | --- |
| `ms` | Milliseconds |
| `s` | Seconds |
| `m` | Minutes |
| `h` | Hours |
| `d` | Days |
| `w` | Weeks |
| `mon` | Months | `1 mon = (365 days / 12)`
| `y` | Years |

<!-- Realms -->
[Client]: https://wiki.facepunch.com/gmod/States#client
[Server]: https://wiki.facepunch.com/gmod/States#client
[Shared]: https://wiki.facepunch.com/gmod/States#other

<!-- Types -->
[number]: https://wiki.facepunch.com/gmod/number
[string]: https://wiki.facepunch.com/gmod/string
[table]: https://wiki.facepunch.com/gmod/table

<!-- Links -->
[UnitData]: https://github.com/TankNut/glua-extensions/wiki/Unit#UnitData
[length]: https://github.com/TankNut/glua-extensions/wiki/Unit#Length
[mass]: https://github.com/TankNut/glua-extensions/wiki/Unit#Mass
[temperature]: https://github.com/TankNut/glua-extensions/wiki/Unit#Temperature
[time]: https://github.com/TankNut/glua-extensions/wiki/Unit#Time