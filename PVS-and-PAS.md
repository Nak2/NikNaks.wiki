PVS (Potentially Visible Set) and PAS (Potentially Audible Set) is a set of collection of [VisLeaf]'s, which might be visible from a given location.
Thanks to them being per-compiled by hammer, it is a very fast method of checking areas.

PVS is mostly used for render-checks, while NPC's are known to use PAS to react to sounds.

> See more at: 
> - https://developer.valvesoftware.com/wiki/PVS
> - https://developer.valvesoftware.com/wiki/PAS
> - https://developer.valvesoftware.com/wiki/Visibility_optimization

----

PVS and PAS are generated from the map-file, but I've added a few helper functions to make it easier for checks and calculations for the map you're currently on.
For anything more advanced, you need to use the [BSPObject].

|Returns | Functions | Description |
|--------|-----------|-------------|
|[PVS]   | NikNaks.PVS()|Returns the PVS from the EyePos ( CLIENT ONLY! )|
[Boolean]| NikNaks.PVS.IsPositionVisible( Vector position, Vector position 2)|Returns true if the two positions is in same PVS.
|[PAS]   | NikNaks.PAS()|Returns the PAS from the EyePos ( CLIENT ONLY! )|
[Boolean]| NikNaks.PAS.IsPositionVisible( Vector position, Vector position 2)|Returns true if the two positions is in same PAS.


[Number]: https://wiki.facepunch.com/gmod/number
[String]: https://wiki.facepunch.com/gmod/string
[Table]: https://wiki.facepunch.com/gmod/table
[Boolean]: https://wiki.facepunch.com/gmod/boolean
[Angle]: https://wiki.facepunch.com/gmod/Angle
[Vector]: https://wiki.facepunch.com/gmod/Vector
[Color]: https://wiki.facepunch.com/gmod/Color
[nil]: https://wiki.facepunch.com/gmod/nil
[IMaterial]: https://wiki.facepunch.com/gmod/IMaterial
[BSPObject]: BSP-Parser#bsp-parser
[StaticProp]: https://github.com/Nak2/NikNaks/wiki/Static-Props
[BitBuffer]: https://github.com/Nak2/NikNaks/wiki/BitBuffer
[Cubemap]: https://github.com/Nak2/NikNaks/wiki/BSP-Parser/#bsp-cubemap-data
[VisLeaf]:https://github.com/Nak2/NikNaks/wiki/BSP-Parser#bsp-visleafs--node-data
[PVS]:https://github.com/Nak2/NikNaks/wiki/PVS-and-PAS
[PAS]:https://github.com/Nak2/NikNaks/wiki/PVS-and-PAS
