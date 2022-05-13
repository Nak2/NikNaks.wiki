> **Note:** Mimics Sources NodeGraph system and load .ain files. Any changes to the NodeGraph won't carry on to the C++ based one. Unless you replace the .ain file.


|Functions                                                                   | Returns     | Description |
|----------------------------------------------------------------------------|-------|-----------------|
<nobr>![alt text][sh]<nobr>NodeGraph.GetMap()                                |[NodeGraph], [AIN_ERROR_*]|Returns the nodegraph for the current map and caches it
<nobr>![alt text][sh]<nobr>NodeGraph.LoadAin( fileName&nbsp;=&nbsp;[nil] )   |[NodeGraph], [AIN_ERROR_*]|Loads the file and returns a nodegraph object. If no files given it will return the current map's nodegraph.

* AIN_ERROR_VERSIONNUM
* AIN_ERROR_ZONEPATCH 	( This just indecates there was zone-errors in the AIN file, and they got patched )

```
There are 3 valid node types:
* NODE_TYPE_GROUND
* NODE_TYPE_AIR
* NODE_TYPE_CLIMB
```

<details><summary>Hull and CAP / Move Enums</summary>

[Hull Enums](https://wiki.facepunch.com/gmod/Enums/HULL): ( NN recreates these on the client )
```
* HULL_HUMAN 			= 0	--	30w, 73t		// Combine, Stalker, Zombie...
* HULL_SMALL_CENTERED 	= 1	--	40w, 40t		// Scanner
* HULL_WIDE_HUMAN		= 2	--	?				// Vortigaunt
* HULL_TINY				= 3	--	24w, 24t		// Headcrab
* HULL_WIDE_SHORT		= 4	--	?				// Bullsquid
* HULL_MEDIUM			= 5	--	36w, 65t		// Cremator
* HULL_TINY_CENTERED	= 6	--	16w, 8t			// Manhack 
* HULL_LARGE			= 7	--	80w, 100t		// Antlion Guard
* HULL_LARGE_CENTERED 	= 8	--	?				// Mortar Synth / Strider
* HULL_MEDIUM_TALL		= 9	--	36w, 100t		// Hunte
```
[Move Enums](https://wiki.facepunch.com/gmod/Enums/CAP) ( NN recreates these 4 on the client )
```
CAP_MOVE_GROUND	= 0x01 -- walk/run
CAP_MOVE_JUMP	= 0x02 -- jump/leap
CAP_MOVE_FLY	= 0x04 -- can fly, move all around
CAP_MOVE_CLIMB	= 0x08 -- climb ladders
```
> **Note:** You can combine these with `bit.bor( CAP_MOVE_GROUND, CAP_MOVEJUMP, CAP_MOVE_CLIMB )`
</details>

<details><summary>PathFind Functions</summary>

PathFinding accepts a table of options on how the path should be gennerated.
```
options.MaxDistance = 100000
options.BitCapability = CAP_MOVE_GROUND or CAP_MOVE_FLY, depending on NODE_TYPE
options.JumpMultiplier = 1.4
options.ClimbMultiplier = 1.2
```
> You can make your own generator to tell how the pathfind should be made:<br>generator( [ain_node] current, [ain_node] neighbor, CAP_MOVE, BitCapability, [Number] NormalCost  )

|PathFind Functions                                                                        | Returns     | Description |
|----------------------------------------------------------------------------|-------------|-----------------|
<nobr>![alt text][sh]<nobr>[NodeGraph]:CanMaybeReach( [Vector] start_pos, [Vector] end_pos, NODE_TYPE = NODE_TYPE_GROUND, HULL = HULL_HUMAN, [Number] MaxDistance = [nil] )|[Boolean]|A cheap lookup function. Checks to see if we can reach the position using nearby nodes.
<nobr>![alt text][sh]<nobr>[NodeGraph]:PathFind( [Vector] start_pos, [Vector] end_pos, NODE_TYPE = NODE_TYPE_GROUND, [Table] options = [nil], HULL = HULL_HUMAN, [Function] generator = [nil] )|[LPathFollower] or [boolean]|A* pathfinding using the NodeGraph. Will return false if unable to create a path.
<nobr>![alt text][sh]<nobr>[NodeGraph]:PathFindASync( [Vector] start_pos, [Vector] end_pos, callback, NODE_TYPE = NODE_TYPE_GROUND, [Table] options = [nil], HULL = HULL_HUMAN, generator = [nil] )|       |A* pathfinding using the NodeGraph. Returns the result in the callback. Calculates 20 paths pr tick.

</details>


<details><summary>NodeGraph Functions</summary>

|NodeGraph Functions                                                                        | Returns     | Description |
|----------------------------------------------------------------------------|-------------|-----------------|
<nobr>![alt text][sh]<nobr>[NodeGraph]:GetVersion()                          |[Number] |Returns the AIN version. Should be 37.
<nobr>![alt text][sh]<nobr>[NodeGraph]:GetMapVersion()                       |[Number] |Returns the AIN map-version.
<nobr>![alt text][sh]<nobr>[NodeGraph]:GetNode([Number] id )                 |[ain_node]|Returns the given ain_node at said ID.
<nobr>![alt text][sh]<nobr>[NodeGraph]:GetAllNodes()                         |[Table]|Returns all nodes on the NodeGraph with the ID as keys.
<nobr>![alt text][sh]<nobr>[NodeGraph]:FindNode( [Vector] position, NODE_TYPE = NODE_TYPE_GROUND, Zone = [nil], HULL = HULL_HUMAN )|[ain_node]|Returns the nearestnode with the given parameters.
<nobr>![alt text][sh]<nobr>[NodeGraph]:FindHintNode( [Vector] position, NODE_TYPE = NODE_TYPE_GROUND, HintType, HintGroup, Zone = [nil], HULL = HULL_HUMAN )[ain_node]|Returns the nearest node with said HintType and parameters.
<nobr>![alt text][sh]<nobr>[NodeGraph]:FindNodeWithHull( [Vector] position, NODE_TYPE = NODE_TYPE_GROUND, Zone = [nil], HULL = HULL_HUMAN )|[ain_node]|Returns thenearest node with a connection matching the hull.
<nobr>![alt text][sh]<nobr>[NodeGraph]:GenerateZones()                       |            |Overrides and generates all the zones in the nodegraph. This can fix zone-errors.
<nobr>![alt text][sh]<nobr>[NodeGraph]:SaveAin( [String] fileName )          |            |Saves the nodegraph to a file.
<nobr>![alt text][sh]<nobr>[NodeGraph]:SaveToBuf()                           |[ByteBuffer]|Returns the nodegraph as a bytebuffer.
	
</details>

## Nodes
Notes are points placed on the NodeGraph that NPC's can pathfind to.
<details><summary>Node Functions</summary>

> **Note:** HintData are stored as a table on the node with the key "hint": [ain_node].hint

|Node Functions                                                                        | Returns     | Description |
|------------------------------------------------------------------|---------|-----------------|
<nobr>![alt text][sh]<nobr>[ain_node]:IsNodeType( NODE_TYPE )      |[Boolean]|Returns true if the node_type match.
<nobr>![alt text][sh]<nobr>[ain_node]:GetAllGridNodes()            |[Table]  |A function returning all nodes connected to this one. A bit costly.
<nobr>![alt text][sh]<nobr>[ain_node]:GetConnections()             |[Table]  |Returns all the connections from this node.
<nobr>![alt text][sh]<nobr>[ain_node]:GetConnectionsByHull( Hull ) |[Table]  |Returns all the connections from this node, with said hull that aren't invalid.
<nobr>![alt text][sh]<nobr>[ain_node]:GetID()                      |[Number] |Returns the node ID
<nobr>![alt text][sh]<nobr>[ain_node]:GetInfo()                    |[Number] |Returns the node info.
<nobr>![alt text][sh]<nobr>[ain_node]:GetMoveType()                |[Number] |Returns the move-type to this node.
<nobr>![alt text][sh]<nobr>[ain_node]:GetPos( Hull )               |[Vector] |Returns the node position
<nobr>![alt text][sh]<nobr>[ain_node]:GetType()                    |NODE_TYPE|Returns the node type
<nobr>![alt text][sh]<nobr>[ain_node]:GetYaw()                     |[Number] |Returns the node YAW
<nobr>![alt text][sh]<nobr>[ain_node]:GetZone()                    |[Number] |Returns the node zone. It should match any notes connected to this one.
<nobr>![alt text][sh]<nobr>[ain_node]:IsValid()                    |[Boolean]|Returns true if the node is valid.
<nobr>![alt text][sh]<nobr>[ain_node]:RemoveFromClosedList()       |         |Removes the node from the closed list.

</details>

<details><summary>Link Functions ( Not implimented functions yet. They're stored on `NodeGraph._links` )</summary>

|Links                                                                       | Returns         | Description |
|------------------------------------------------------------------|---------|-----------------|
<nobr>![alt text][sh]<nobr>[ain_link]:GetDestID()                  |[Nuber]  |Returns the node IF of the distination node.
<nobr>![alt text][sh]<nobr>[ain_link]:GetID()                      |[Number] |Returns the link ID
<nobr>![alt text][sh]<nobr>[ain_link]:GetMove(, HULL )             |[Number] |Returns the move bitflags
<nobr>![alt text][sh]<nobr>[ain_link]:GetSrcID()                   |[Number] |Returns the node ID of the source node.
<nobr>![alt text][sh]<nobr>[ain_link]:HasMoveFlag(, HULL, flag )   |[Boolean]|Checks to see if it has any of said move flag

</details>

<details><summary>A* Functions</summary>

|A* Node Functions                                                                        | Returns     | Description |
|--------------------------------------------------------------------|-------|-----------------|
<nobr>![alt text][sh]<nobr>[ain_node]:IsClosed()                     |[Boolean]|Returns true if the node is within the closed list.
<nobr>![alt text][sh]<nobr>[ain_node]:IsOpen()                       |[Boolean]|Returns true if the node is on the open list
<nobr>![alt text][sh]<nobr>[ain_node]:IsOpenListEmpty()              |[Boolean]|Retursn true if the open list is empty
<nobr>![alt text][sh]<nobr>[ain_node]:SetMoveType( CAP_MOVE )        |       |Sets the move-type to this node.
<nobr>![alt text][sh]<nobr>[ain_node]:SetTotalCost( [Number] cost )  |       |Sets the total cost
<nobr>![alt text][sh]<nobr>[ain_node]:UpdateOnOpenList()             |       |Updates the open list
<nobr>![alt text][sh]<nobr>[ain_node]:AddToClosedList()              |       |Adds the node to the closed list.
<nobr>![alt text][sh]<nobr>[ain_node]:AddToOpenList()                |       |Adds the node to the open list
<nobr>![alt text][sh]<nobr>[ain_node]:GetCostSoFar()                 |[Number] |Returns the cost so far
<nobr>![alt text][sh]<nobr>[ain_node]:GetTotalCost()                 |[Number] |Returns the total cost
<nobr>![alt text][sh]<nobr>[ain_node]:SetCostSoFar( [Number] cost )  |       |Sets the cost for pathfinding.
<nobr>![alt text][sh]<nobr>[ain_node]:PopOpenList()                  |       |Pops the open list and returns the kiwest total cost node.

</details>

[Number]: https://wiki.facepunch.com/gmod/number
[String]: https://wiki.facepunch.com/gmod/string
[Table]: https://wiki.facepunch.com/gmod/table
[Boolean]: https://wiki.facepunch.com/gmod/boolean
[Angle]: https://wiki.facepunch.com/gmod/Angle
[Vector]: https://wiki.facepunch.com/gmod/Vector
[Color]: https://wiki.facepunch.com/gmod/Color
[nil]: https://wiki.facepunch.com/gmod/nil
[Function]: https://wiki.facepunch.com/gmod/function

[NodeGraph]: NodeGraph
[ain_node]: NodeGraph#Nodes
[ByteBuffer]: ByteBuffer
[LPathFollower]: LPathFollower

[sv]: https://i.imgur.com/ms7VOvb.png "Server"
[sh]: https://i.imgur.com/OEu9WCI.png "Shared"
[cl]: https://i.imgur.com/Ob2t9EU.png "Client"