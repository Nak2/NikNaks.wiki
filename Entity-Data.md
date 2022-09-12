Functions to retrieve the raw entity data from the BSP.
Map-creators can store any type of data onto these entities.

> ***Note:** I think [BSPObject]:FindInX functions are slower, than ents.FindInX as the engine use a grid system.

|Returns | Functions | Description |
|--------|-----------|-------------|
|[Table]|[BSPObject]:GetEntity(&nbsp;[Number]&nbsp;index&nbsp;)|Returns the raw entity data said entity.|
|[Table]|[BSPObject]:GetEntities()|Returns a list of all entity-data for said map.|
|[Table]|[BSPObject]:FindInSphere(&nbsp;[Vector]&nbsp;origin, [Number]&nbsp;radius&nbsp;)|Returns a list of entity data, within the specified sphere.|
|[Table]|[BSPObject]:FindInBox(&nbsp;[Vector]&nbsp;boxMins, [Vector]&nbsp;boxMaxs&nbsp;)|Returns a list of entity data, within the specified box.|
|[Table]|[BSPObject]:FindByName(&nbsp;[String]&nbsp;name&nbsp;)|Returns a list of entity data, matching the name ( targetname ).|
|[Table]|[BSPObject]:FindByModel(&nbsp;[String]&nbsp;model&nbsp;)|Returns a list of entity data, matching the model.|
|[Table]|[BSPObject]:FindByClass(&nbsp;[String]&nbsp;class&nbsp;)|Returns a list of entity data, matching the class.|

Some data are automatically parsed: `origin`, `angles`, `rendercolor` and a few more.

Example of Entity[7] within gm_construct.bsp.
```
] lua_run PrintTable( NikNaks.CurrentMap:GetEntities()[7] )
> PrintTable( NikNaks.CurrentMap:GetEntities()[7] )...
_cone	=	40
_exponent	=	1
_inner_cone	=	30
_light	=	255 255 255 400
_lightHDR	=	-1 -1 -1 1
_lightscaleHDR	=	1
_quadratic_attn	=	1
angles	=	-90.000 0.000 0.000
classname	=	light_spot
hammerid	=	1199
origin	=	1600.000000 -448.000000 19.006701
pitch	=	-90
style	=	0

```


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