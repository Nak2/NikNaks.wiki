## Static Props
Static Props are models baked into the map. These objects can't move, animate or be retrieved by other means.

> **Note:** These objects created by [Map.ReadBSP](https://github.com/Nak2/NikNaks/wiki/BSP-Parser) are only a reference to the object within the mapfile.

|StaticProp Functions                                                               | Returns   | Description |
|----------------------------------------------------------------------------|-------|-----------------|
<nobr>![alt text][sh]<nobr>[StaticProp]:GetAngles()                  |[Angle]  |Returns the angle
<nobr>![alt text][sh]<nobr>[StaticProp]:GetColor()                   |[Color]  |Returns the color.
<nobr>![alt text][sh]<nobr>[StaticProp]:GetDisableX360()             |[Boolean]|Returns true if the static prop is disabled on X360.
<nobr>![alt text][sh]<nobr>[StaticProp]:GetFlags()                   |[Number] |Returns the flags.
<nobr>![alt text][sh]<nobr>[StaticProp]:GetIndex()                   |[Number] |Returns the index.
<nobr>![alt text][sh]<nobr>[StaticProp]:GetLightingOrigin()          |[Vector] |Returns the lighting origion.
<nobr>![alt text][sh]<nobr>[StaticProp]:GetModel()                   |[String] |Returns the model
<nobr>![alt text][sh]<nobr>[StaticProp]:GetModelBounds()             |[Vector] |Returns the model bounds.
<nobr>![alt text][sh]<nobr>[StaticProp]:GetPos()                     |[Vector] |Returns the position
<nobr>![alt text][sh]<nobr>[StaticProp]:GetScale()                   |[Number]    |Returns the model scale.
<nobr>![alt text][sh]<nobr>[StaticProp]:GetSkin()                    |[Number] |Returns the skin
<nobr>![alt text][sh]<nobr>[StaticProp]:GetSolid()                   |[Number] |Returns the solid enum. See: [SOLID_ENUM](https://wiki.facepunch.com/gmod/Enums/SOLID)
<nobr>![alt text][sh]<nobr>[StaticProp]:HasFlag( [Number]&nbsp;flag )|[Boolean]|Returns true if the staticprop has a flag.


> **Note:** Use GetLumpString if you're going to parse a string. It is much faster than GetLump.

[sv]: https://i.imgur.com/ms7VOvb.png "Server"
[sh]: https://i.imgur.com/OEu9WCI.png "Shared"
[cl]: https://i.imgur.com/Ob2t9EU.png "Client"

[Number]: https://wiki.facepunch.com/gmod/number
[String]: https://wiki.facepunch.com/gmod/string
[Table]: https://wiki.facepunch.com/gmod/table
[Boolean]: https://wiki.facepunch.com/gmod/boolean
[Angle]: https://wiki.facepunch.com/gmod/Angle
[Vector]: https://wiki.facepunch.com/gmod/Vector
[Color]: https://wiki.facepunch.com/gmod/Color
[nil]: https://wiki.facepunch.com/gmod/nil
[ByteBuffer]: https://github.com/Nak2/NikNaks/wiki/ByteBuffer
[BSPObject]: https://github.com/Nak2/NikNaks/wiki/ByteBuffer
[StaticProp]: https://github.com/Nak2/NikNaks/wiki/Static-Props

