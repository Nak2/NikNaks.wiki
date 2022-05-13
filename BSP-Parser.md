## BSP Parser
The BSP Parser offers a lot of map-functions and data.

|Map Functions                                                               | Returns   | Description |
|----------------------------------------------------------------------------|-------|-----------------|
<nobr>![alt text][sh]<nobr>Map.ReadBSP( [String]&nbsp;fileName&nbsp;=[nil] ) |[BSPObject], BSP_ERROR_CODE|Reads the BSP file and returns it as an object. If no file given, it will return the current map.

* BSP_ERROR_FILECANTOPEN
* BSP_ERROR_NOT_BSP
* BSP_ERROR_TOO_NEW
* BSP_ERROR_FILENOTFOUND

<details><summary>Map Alias Functions. ( These are the same as mostly BSPObject.Functions for the current map )</summary>

|Map Alias Functions                                                         | Returns   | Description |
|----------------------------------------------------------------------------|-------|-----------------|
<nobr>![alt text][sh]<nobr>Map.GetMapFile()                                  |[String] |Returns the mapfile.
<nobr>![alt text][sh]<nobr>Map.GetVersion()                                  |[Number] |Returns the current map-version.
<nobr>![alt text][sh]<nobr>Map.GetMapName()                                  |[String] |Returns the current mapname.
<nobr>![alt text][sh]<nobr>Map.GetMaterials()                                |[Table]  |Returns a list of all materials used by the map
<nobr>![alt text][sh]<nobr>Map.GetTextures()                                 |[Table]  |Returns a list of textures used by the map.
<nobr>![alt text][sh]<nobr>Map.GetTextureData()                              |[Table]  |Returns a list of material-data used by the map
<nobr>![alt text][sh]<nobr>Map.GetLump( [Number]&nbsp;lump_id )                 |[ByteBuffer]|Returns the data lump as a bytebuffer. This will also be cached onto the BSP object.
<nobr>![alt text][sh]<nobr>Map.ClearLump( [Number]&nbsp;lump_id )               |       |Deletes cached lummp_data
<nobr>![alt text][sh]<nobr>Map.GetLumpString( [Number]&nbsp;lump_id )           |[String] |Returns the data lump as a string.
<nobr>![alt text][sh]<nobr>Map.GetGameLumpHeaders()                             |[Table]  |Returns a list of gamelumps.
<nobr>![alt text][sh]<nobr>Map.GetGameLump( [Any]&nbsp;gameLumpID )             |[flags]  |Returns the game lump as a bytebuffer. This will also be cached on the BSP object.
<nobr>![alt text][sh]<nobr>Map.GetStaticProp( [Number]&nbsp;index )             |[StaticProp]|Returns the static-prop object from said index.
<nobr>![alt text][sh]<nobr>Map.GetStaticProps()                                 |[Table]  |Returns a list of staticprops.
<nobr>![alt text][sh]<nobr>Map.GetStaticPropModels()                            |[Table]  |Returns a list of all static-prop models used by the map.
<nobr>![alt text][sh]<nobr>Map.FindStaticByModel( [String]&nbsp;model )         |[Table]  |Returns a list of all static-props matching the model.
<nobr>![alt text][sh]<nobr>Map.FindStaticInBox( [Vector]&nbsp;boxMins, [Vector]&nbsp;boxMaxs )|[Table]  |Returns a list of all static-props, within the specified box.
<nobr>![alt text][sh]<nobr>Map.FindStaticInSphere( [Vector]&nbsp;origin, [Number]&nbsp;radius )|[Table]  |Returns a list of all static-props, within the specified sphere.
<nobr>![alt text][sh]<nobr>Map.GetEntities()                                    |[Table]  |Returns a list of all entities within the BSP.
<nobr>![alt text][sh]<nobr>Map.GetEntity( [Number]&nbsp;index )                 |[Table]  |Returns the raw entity data said entity.
<nobr>![alt text][sh]<nobr>Map.FindByClass( [String]&nbsp;class )               |[Table]  |Returns a list of entity data, matching the class.
<nobr>![alt text][sh]<nobr>Map.FindByModel( [String]&nbsp;model )               |[Table]  |Returns a list of entity data, matching the model.
<nobr>![alt text][sh]<nobr>Map.FindByName( [String]&nbsp;name )                 |[Table]  |Returns a list of entity data, matching the name ( targetname ).
<nobr>![alt text][sh]<nobr>Map.FindGameLump( [Number]&nbsp;GameLumpID )         |[Table] or [nil]|Returns gamelump number, matching the gLumpID.
<nobr>![alt text][sh]<nobr>Map.FindInBox( [Vector]&nbsp;boxMins, [Vector]&nbsp;boxMaxs )|[Table]  |Returns a list of entity data, within the specified box. Note: This (I think) is slower than ents.FindInBox
<nobr>![alt text][sh]<nobr>Map.FindInSphere( [Vector]&nbsp;origin, [Number]&nbsp;radius )|       |Returns a list of entity data, within the specified sphere. Note: This (I think) is slower than ents.FindInSphere
</details>

|BSPObject Map Functions                                                     | Returns   | Description |
|----------------------------------------------------------------------------|-------|-----------------|
<nobr>![alt text][sh]<nobr>[BSPObject]:GetMapFile()                          |[String] |Returns the mapfile.
<nobr>![alt text][sh]<nobr>[BSPObject]:GetVersion()                             |[Number] |Returns the map-version.
<nobr>![alt text][sh]<nobr>[BSPObject]:GetMapName()                             |[String]|Returns the mapname.
<nobr>![alt text][sh]<nobr>[BSPObject]:GetMaterials()                           | [Table] |Returns a list of all materials used by the map
<nobr>![alt text][sh]<nobr>[BSPObject]:GetTextures()                            |[Table]  |Returns a list of textures used by the map.
<nobr>![alt text][sh]<nobr>[BSPObject]:GetTextureData()                         |[Table]  |Returns a list of material-data used by the map
<nobr>![alt text][sh]<nobr>[BSPObject]:GetLump( [Number]&nbsp;lump_id )         |[ByteBuffer]|Returns the data lump as a bytebuffer. This will also be cached onto the BSP object.
<nobr>![alt text][sh]<nobr>[BSPObject]:ClearLump( [Number]&nbsp;lump_id )       ||Deletes cached lummp_data. Useful to do after parsing the data.
<nobr>![alt text][sh]<nobr>[BSPObject]:GetLumpString( [Number]&nbsp;lump_id )   |[String] |Returns the data lump as a datastring.
<nobr>![alt text][sh]<nobr>[BSPObject]:GetGameLump( [Any]&nbsp;gameLumpID )     |[flags]  |Returns the game lump as a bytebuffer. This will also be cached on the BSP object.
<nobr>![alt text][sh]<nobr>[BSPObject]:GetGameLumpHeaders()                     |[Table]  |Returns a list of gamelumps.

<details><summary>BSPObject StaticProp Functions.</summary>

|BSPObject StaticProp Functions                                                      | Returns   | Description |
|----------------------------------------------------------------------------|-------|-----------------|
<nobr>![alt text][sh]<nobr>[BSPObject]:GetStaticProp( [Number]&nbsp;index )     |[StaticProp]|Returns the static-prop object from said index.
<nobr>![alt text][sh]<nobr>[BSPObject]:GetStaticProps()                         |[Table]  |Returns a list of staticprops.
<nobr>![alt text][sh]<nobr>[BSPObject]:GetStaticPropModels()                    |[Table]  |Returns a list of all static-prop models used by the map.
<nobr>![alt text][sh]<nobr>[BSPObject]:FindStaticByModel( [String]&nbsp;model ) |[Table]  |Returns a list of all static-props matching the model.
<nobr>![alt text][sh]<nobr>[BSPObject]:FindStaticInBox( [Vector]&nbsp;boxMins, [Vector]&nbsp;boxMaxs )|[Table]  |Returns a list of all static-props, within the specified box.
<nobr>![alt text][sh]<nobr>[BSPObject]:FindStaticInSphere( [Vector]&nbsp;origin, [Number]&nbsp;radius )|[Table]  |Returns a list of all static-props, within the specified sphere.
</details>

<details><summary>BSPObject Entity Functions.</summary>

|BSPObject StaticProp Functions                                                      | Returns   | Description |
|----------------------------------------------------------------------------|-------|-----------------|
<nobr>![alt text][sh]<nobr>[BSPObject]:GetEntity( [Number]&nbsp;index )         |[Table]  |Returns the raw entity data said entity.
<nobr>![alt text][sh]<nobr>[BSPObject]:GetEntities()                            |[Table]  |Returns a list of all entities within the BSP.
<nobr>![alt text][sh]<nobr>[BSPObject]:FindByClass( [String]&nbsp;class )       |[Table]  |Returns a list of entity data, matching the class.
<nobr>![alt text][sh]<nobr>[BSPObject]:FindByModel( [String]&nbsp;model )       |[Table]  |Returns a list of entity data, matching the model.
<nobr>![alt text][sh]<nobr>[BSPObject]:FindByName( [String]&nbsp;name )         |[Table]  |Returns a list of entity data, matching the name ( targetname ).
<nobr>![alt text][sh]<nobr>[BSPObject]:FindInBox( [Vector]&nbsp;boxMins, [Vector]&nbsp;boxMaxs )|[Table]  |Returns a list of entity data, within the specified box. Note: This (I think) is slower than ents.FindInBox
<nobr>![alt text][sh]<nobr>[BSPObject]:FindInSphere( [Vector]&nbsp;origin, [Number]&nbsp;radius )|       |Returns a list of entity data, within the specified sphere. Note: This (I think) is slower than ents.FindInSphere
</details>

<details><summary>BSPObject Geometric Functions. (WIP)</summary>

|BSPObject StaticProp Functions                                                      | Returns   | Description |
|----------------------------------------------------------------------------|-------|-----------------|
<nobr>![alt text][sh]<nobr>[BSPObject]:GetEdges()                               |[Table]  |Returns all edges
<nobr>![alt text][sh]<nobr>[BSPObject]:GetFaces()                               |[Table]  |Returns all faces. ( Warning, uses a lot of memory )
<nobr>![alt text][sh]<nobr>[BSPObject]:GetLeafs()                               |[Table]  |Returns a table of map leafs
<nobr>![alt text][sh]<nobr>[BSPObject]:GetLeafWaterData()                       |[Table]  |Returns a list of LeafWaterData. Holds the data of leaf nodes that are inside water.
<nobr>![alt text][sh]<nobr>[BSPObject]:GetNodes()                               |[Table]  |Returns a table of map nodes
<nobr>![alt text][sh]<nobr>[BSPObject]:GetOriginalFaces()                       |[Table]  |Returns all original faces. ( Warning, uses a lot of memory )
<nobr>![alt text][sh]<nobr>[BSPObject]:GetPlanes()                              |[Table]  |Returns a list of all planes
<nobr>![alt text][sh]<nobr>[BSPObject]:GetSurfEdges()                           |[Table]  |Returns all surfedges
<nobr>![alt text][sh]<nobr>[BSPObject]:GetVertex()                              |[Table]  |Returns an array of coordinates of all the vertices (corners) of brushes in the map geometry.
</details>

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
[BSPObject]: https://github.com/Nak2/NikNaks/wiki/BSP-Parser#bsp-parser
[StaticProp]: https://github.com/Nak2/NikNaks/wiki/Static-Props