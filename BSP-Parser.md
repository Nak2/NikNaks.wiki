The BSP Parser offers a lot of map-functions and data.

You can always get the current map from: `NikNaks.CurrentMap`

```Lua
local ents = NikNaks.CurrentMap:GetEntities()
```
<br>

|Returns | Functions | Description |
|--------|-----------|-------------|
|[BSPObject](BSP-Parser#bsp-parser)[?](https://github.com/Nak2/NikNaks/wiki/Optional-Parameters), BSP_ERROR_CODE |NikNaks.Map(&nbsp;[String](https://wiki.facepunch.com/gmod/string)[?](https://github.com/Nak2/NikNaks/wiki/Optional-Parameters) fileName&nbsp;)|Reads the BSP file and returns it as an object. If no fileName given, will read the current map.|

* BSP_ERROR_FILECANTOPEN
* BSP_ERROR_NOT_BSP
* BSP_ERROR_TOO_NEW
* BSP_ERROR_FILENOTFOUND

<br>

|Returns | Functions | Description |
|--------|-----------|-------------|
|[String]|[BSPObject]:GetMapName()|Returns the mapname.|
|[String]|[BSPObject]:GetMapFile()|Returns the mapfile.|
|[Number]|[BSPObject]:GetVersion()|Returns the map-version.|
|[Number]|[BSPObject]:GetSize()|Returns the map-size in bytes.|
|[String]|[BSPObject]:GetDetailMaterial()|Returns the detail-metail the map uses.|
|[Boolean]|[BSPObject]:IsColdWorld()|Returns true if the map has the coldworld-flag.|
|[Vector]|[BSPObject]:WorldMin()|Returns the min-positions where brushes are within the map.|
|[Vector]|[BSPObject]:WorldMax()|Returns the max-positions where brushes are within the map.|
|[Vector], [Vector]|[BSPObject]:GetBrushBounds()|Returns the min-/max-positions where brushes are within the map.|
|[Boolean]|[BSPObject]:IsOutsideMap(&nbsp;[Vector] position&nbsp;)|Returns true if the position is outside of the map.|

- [BSP Entity Data](https://github.com/Nak2/NikNaks/wiki/Entity-Data) retrieves the Entity-Data.<br>
- [BSP Static Props](https://github.com/Nak2/NikNaks/wiki/Static-Props) retrieves the Static-Props.
<details><summary>BSP LumpData</summary>

|Returns | Functions | Description |
|--------|-----------|-------------|
|[BitBuffer]|[BSPObject]:GetLump(&nbsp;[Number] lump_id&nbsp;)|Returns the data lump as a bytebuffer. This will also be cached onto the BSP object.|
|[Number]|[BSPObject]:GetLumpVersion(&nbsp;[Number] lump_id&nbsp;)|Returns the lump version|
|[String]|[BSPObject]:GetLumpString(&nbsp;[Number] lump_id&nbsp;)|Returns the data lump as a datastring.
||[BSPObject]:ClearLump(&nbsp;[Number] lump_id&nbsp;)|Deletes cached lummp_data.|
|[Table]|[BSPObject]:FindGameLump(&nbsp;[Number] GameLumpID&nbsp;)|Returns gamelump number, matching the gLumpID.|
|[Table]|[BSPObject]:GetGameLumpHeaders()|Returns a list of gamelumps.|
|[BitBuffer], version, flags|[BSPObject]:GetGameLump(&nbsp;[Number] gameLumpID&nbsp;)|Returns the game lump as a bytebuffer. This will also be cached on the BSP object.|

> **Note:** Use GetLumpString if you're going to parse a string. It is much faster than GetLump.

</details>

<details><summary>BSP Skybox Data</summary>

|Returns | Functions | Description |
|--------|-----------|-------------|
|[Boolean]|[BSPObject]:HasSkyBox()|Returns true if the map has a 3D skybox.|
|[Vector]|[BSPObject]:GetSkyBoxPos()|Returns the skybox position. Returns [0,0,0] if none are found.|
|[Number]|[BSPObject]:GetSkyBoxScale()|Returns the skybox scale. Returns 1 if none are found.|
|[Vector]|[BSPObject]:WorldToSkyBox(&nbsp;[Vector] vec&nbsp;)| Returns a position in the skybox that matches the one in the world.|
|[Vector]|[BSPObject]:SkyBoxToWorld(&nbsp;[Vector] vec&nbsp;)| Returns a position in the world that matches the one in the skybox.|
|[Boolean]|[BSPObject]:IsRenderingSkyboxAtPosition(&nbsp;[Vector] position&nbsp;)|Returns true if the skybox is rendering at this position. Note: Seems to be true in EP2 and beyond regardless of position.|
|[Vector], [Vector]|[BSPObject]:GetSkyboxSize()|Returns the min-/max size of the skybox.|

</details>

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
[BSPObject]: BSP-Parser#bsp-parser
[StaticProp]: Static-Props
[BitBuffer]: https://github.com/Nak2/NikNaks/wiki/BitBuffer