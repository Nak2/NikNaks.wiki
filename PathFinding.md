## PathFinding
NNN features two different types of systems where both returns a [LPathFollow]() object.<br>
This allows you to choose between the two systems or swap at will.


### NodeGraph
Mimics Sources NodeGraph system and load .ain files.
The system are also able to pull down hint-nodes, self-patch zone errors and more.

|Functions                                                                   | Returns     | Description |
|----------------------------------------------------------------------------|-------|-----------------|
<nobr>![alt text][sh]<nobr>NodeGraph.GetMap()                                 |[NodeGraph], [AIN_ERROR_*]|Returns the nodegraph for the current map and caches it
<nobr>![alt text][sh]<nobr>NodeGraph.LoadAin( fileName&nbsp;=&nbsp;[nil] )    |[NodeGraph], [AIN_ERROR_*]|Loads the file and returns a nodegraph object. If no files given it will return the current map's nodegraph.

* AIN_ERROR_VERSIONNUM
* AIN_ERROR_ZONEPATCH 	( This just indecates there was zone-errors in the AIN file, and they got patched )

##### All NodeGraph functions.

### NNN ( NikNaks Navigation )
An alternative to NAV.
It is up to 99% smaller filesize than NAV, has more features, allows for flying NPCs and fully Lua based.

> **Note:** Still WIP

|Functions                                                                   | Returns     | Description |
|----------------------------------------------------------------------------|-------|-----------------|
<nobr>![alt text][sh]<nobr>NNN.CreateNew()                                   |[NNN_Mesh]|Returns an empty NNN-Mesh.
<nobr>![alt text][sh]<nobr>NNN.Load( [String] fileName&nbsp;=&nbsp;[nil] )              |[NNN_Mesh]|Loads the NNN file and returns a NNN-Mesh. If no file given, it will load any with the current mapname.
<nobr>![alt text][sh]<nobr>NNN.GenerateFromNav( [String] NAVFile = [nil], [String] BSPFile = [nil] ) |[NNN_Mesh]|Generates a new NNN-Mesh from the given NAVFile and BSPFile. If no file given, it will load any mathcing the current mapname.

> **Note:** Generating NNN won't make it save. You need to run NNN_Mesh:Save() on it.

##### All NNN functions.<br>

[sv]: https://i.imgur.com/ms7VOvb.png "Server"
[sh]: https://i.imgur.com/OEu9WCI.png "Shared"
[cl]: https://i.imgur.com/Ob2t9EU.png "Client"

[String]: https://wiki.facepunch.com/gmod/string
[nil]: https://wiki.facepunch.com/gmod/nil
[ByteBuffer]: https://github.com/Nak2/NikNaks/wiki/ByteBuffer
[BSPObject]: https://github.com/Nak2/NikNaks/wiki/ByteBuffer
[StaticProp]: https://github.com/Nak2/NikNaks/wiki/Static-Props
[NodeGraph]: wip
[NNN_Mesh]: wip
