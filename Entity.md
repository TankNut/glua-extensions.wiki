Extensions for the [Entity] metatable.

| Table of Contents |
| --- |
[Entity:SetForceTransmit()](#entitysetforcetransmit)

## Entity:SetForceTransmit()
```c#
[SERVER]
Entity:SetForceTransmit(bool force)
```
### Description
Forces the entity to be considered in [PVS](https://developer.valvesoftware.com/wiki/PVS) for networking purposes.

### Arguments
1. **[bool] force**<br>true to force the entity to transmit, false to make it obey normal PVS rules.

#### Example
This will make NPC's and players always transmit, allowing their positions to be known in real-time even when in another room.
```lua
if SERVER then
	hook.Add("OnEntityCreated", "ForceTransmitMobs", function(ent)
		if IsValid(ent) and (ent:IsNPC() or ent:IsPlayer()) then
			ent:SetForceTransmit(true)
		end
	end)
end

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
[Entity]: https://wiki.facepunch.com/gmod/entity