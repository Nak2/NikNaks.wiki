Functions to retrieve the raw entity data from the BSP.
Map-creators can store any type of data onto these entities.

> ***Note:** I think [BSPObject]:FindInX functions are slower, than ents.FindInX as the engine use a grid system.

|Returns | Functions | Description |
|--------|-----------|-------------|
|[Table]|[BSPObject]:GetEntity(&nbsp;[Number]&nbsp;index&nbsp;)|Returns the raw entity data said entity.|
|[Table]|[BSPObject]:FindInSphere(&nbsp;[Vector]&nbsp;origin, [Number]&nbsp;radius&nbsp;)|Returns a list of entity data, within the specified sphere.|
|[Table]|[BSPObject]:FindInBox(&nbsp;[Vector]&nbsp;boxMins, [Vector]&nbsp;boxMaxs&nbsp;)|Returns a list of entity data, within the specified box.|
|[Table]|[BSPObject]:FindByName(&nbsp;[String]&nbsp;name&nbsp;)|Returns a list of entity data, matching the name ( targetname ).|
|[Table]|[BSPObject]:FindByModel(&nbsp;[String]&nbsp;model&nbsp;)|Returns a list of entity data, matching the model.|
|[Table]|[BSPObject]:FindByClass(&nbsp;[String]&nbsp;class&nbsp;)|Returns a list of entity data, matching the class.|

[sv]: https://i.imgur.com/ms7VOvb.png "Server"
[sh]: https://i.imgur.com/OEu9WCI.png "Shared"
[cl]: https://i.imgur.com/Ob2t9EU.png "Client"
[Number]: https://wiki.facepunch.com/gmod/number
[String]: https://wiki.facepunch.com/gmod/string
[Table]: https://wiki.facepunch.com/gmod/table
[Bool]: https://wiki.facepunch.com/gmod/boolean
[Bool]: https://wiki.facepunch.com/gmod/boolean
[Vector]: https://wiki.facepunch.com/gmod/Vector
[Angle]: https://wiki.facepunch.com/gmod/Angle
[Entity]: https://wiki.facepunch.com/gmod/Entity
[IMaterial]: https://wiki.facepunch.com/gmod/IMaterial
[Function]: https://wiki.facepunch.com/gmod/function
[Color]: https://wiki.facepunch.com/gmod/Color
[BSPObject]: BSP-Parser#bsp-parser