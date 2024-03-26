A library for converting quantities between different units.

| Table of Contents |
| --- |
[unit.Convert()](#unitconvert)
[unit.Length()](#unitlength)
[unit.Mass()](#unitmass)
[unit.Temperature()](#unittemperature)
[unit.Time()](#unittime)
[UnitData](#unitdata)
[Units](#units)

## unit.Convert()
```c#
[SHARED]
number = unit.Convert(UnitData data, number value, string fromUnit, string toUnit)
```
### Description
Converts the supplied value from one unit to another based on the supplied [UnitData].

### Arguments
1. **[UnitData] data**<br>The data source to use for the conversion.
2. **[number] value**<br>The value to convert.
3. **[string] fromUnit**<br>The unit to convert the value from.
4. **[string] toUnit**<br>The unit to convert the value to.

## unit.Length()
```c#
[SHARED]
number = unit.Length(number value, string fromUnit, string toUnit)
```
### Description
Converts the supplied value from one [length] unit to another.

### Arguments
2. **[number] value**<br>The value to convert.
3. **[string] fromUnit**<br>The unit to convert the value from.
4. **[string] toUnit**<br>The unit to convert the value to.

#### Example
Prints out the distance between the player's eyes and whatever they're looking at, both in source units and meters.
```lua
if CLIENT then
	local distance = LocalPlayer():GetEyeTrace().Fraction * 32768

	print(distance) -- 3337.000...
	print(unit.Length(distance, "u", "m")) -- 63.569...
end
```

## unit.Mass()
```c#
[SHARED]
number = unit.Mass(number value, string fromUnit, string toUnit)
```
### Description
Converts the supplied value from one [mass] unit to another.

### Arguments
2. **[number] value**<br>The value to convert.
3. **[string] fromUnit**<br>The unit to convert the value from.
4. **[string] toUnit**<br>The unit to convert the value to.

## unit.Temperature()
```c#
[SHARED]
number = unit.Temperature(number value, string fromUnit, string toUnit)
```
### Description
Converts the supplied value from one [temperature] unit to another.

### Arguments
2. **[number] value**<br>The value to convert.
3. **[string] fromUnit**<br>The unit to convert the value from.
4. **[string] toUnit**<br>The unit to convert the value to.

## unit.Time()
```c#
[SHARED]
number = unit.Length(number value, string fromUnit, string toUnit)
```
### Description
Converts the supplied value from one [time] unit to another.

### Arguments
2. **[number] value**<br>The value to convert.
3. **[string] fromUnit**<br>The unit to convert the value from.
4. **[string] toUnit**<br>The unit to convert the value to.

## UnitData
A [table] with the following structure:
```lua
local data = {
    ["unit"] = 1, -- Direct
    ["unit2"] = { -- Callbacks
        From = function(value) return value + 1 end,
        To = function(value) return value - 1 end
    }
}
```

Note: Keys should be **lowercase** only as units are passed through [string.lower](https://wiki.facepunch.com/gmod/string.lower).

For direct conversion, numbers are first multiplied by the unit's value to standardize them and then divided by the other unit's value to translate them to the new unit.

For callbacks, the To or From function is called based on which direction the value is moving.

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
[UnitData]: #UnitData
[length]: #Length
[mass]: #Mass
[temperature]: #Temperature
[time]: #Time