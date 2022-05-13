LPathFollower is a custom object to hold PathFind results.
The idea is that these can be used on multiple NPC's, unlike [PathFollower](https://wiki.facepunch.com/gmod/PathFollower).

Both NNN and NodeGraph returns this object.

[Move Enums](https://wiki.facepunch.com/gmod/Enums/CAP) ( NN recreates these 4 on the client )
```
CAP_MOVE_GROUND	= 0x01 -- walk/run
CAP_MOVE_JUMP	= 0x02 -- jump/leap
CAP_MOVE_FLY	= 0x04 -- can fly, move all around
CAP_MOVE_CLIMB	= 0x08 -- climb ladders
```
> **Note:** You can combine these with `bit.bor( CAP_MOVE_GROUND, CAP_MOVEJUMP, CAP_MOVE_CLIMB )`

|Functions                                                                          | Returns       | Description |
|-----------------------------------------------------------------------------------|---------------|-----------------|
<nobr>![alt text][sh]<nobr>[LPathFollower].CreatePathFollower([Vector] start_pos )  |[LPathFollower]|Creates an empty path-follower with a starting position.

|Functions                                                                         | Returns | Description |
|----------------------------------------------------------------------------------|---------|----------------|
<nobr>![alt text][sh]<nobr>[LPathFollower]:GetStart()                              |[Vector] |Returns the starting position of the path
<nobr>![alt text][sh]<nobr>[LPathFollower]:GetEnd()                                |[Vector] |Returns the ending position of the path (Note, will update if the target is an entity)
<nobr>![alt text][sh]<nobr>[LPathFollower]:GetAge()                                |[Number] |Returns the age of the path.
<nobr>![alt text][sh]<nobr>[LPathFollower]:ResetAge()                              |         |Resets the age of the path.
<nobr>![alt text][sh]<nobr>[LPathFollower]:GetLength()                             |[Number] |Returns the length of the path
<nobr>![alt text][sh]<nobr>[LPathFollower]:AddSegment( [Vector] from, [Vector] to, [Number] curvature, CAP_MOVE )|       |Adds a segment
<nobr>![alt text][sh]<nobr>[LPathFollower]:FirstSegment()                          |[Table]  |Returns the first segment.
<nobr>![alt text][sh]<nobr>[LPathFollower]:LastSegment()                           |[Table]  |Returns the last segment
<nobr>![alt text][sh]<nobr>[LPathFollower]:FindClosestSeg( [Vector] position )     |[Table]  |Returns the closest sequence.
<nobr>![alt text][sh]<nobr>[LPathFollower]:GetAllSegments()                        |[Table]  |Returns all segments.
<nobr>![alt text][sh]<nobr>[LPathFollower]:GetClosestPosition( [Vector] position ) |[Vector] |Returns the closest position along the path to said position.
<nobr>![alt text][sh]<nobr>[LPathFollower]:GetPositionOnPath( [Number] distance )  |[Vector] |Returns the position on the path by given distance
<nobr>![alt text][sh]<nobr>[LPathFollower]:FindDistanceFromPath( [Vector] position)|[Number] |Returns the distance from the path.
<nobr>![alt text][sh]<nobr>[LPathFollower]:Invalidate()                            |         |Invalidates the path
<nobr>![alt text][sh]<nobr>[LPathFollower]:IsValid()                               |[Boolean]|Returns true if the path is valid

|Cursor Functions                                                               | Returns | Description |
|-------------------------------------------------------------------------------|---------|----------------|
<nobr>![alt text][sh]<nobr>[LPathFollower]:GetCursorPosition()                  |[Number] |Returns the cursor progress along the path.
<nobr>![alt text][sh]<nobr>[LPathFollower]:MoveCursorToStart()                  |         |Moves the cursor to the start of the path.
<nobr>![alt text][sh]<nobr>[LPathFollower]:MoveCursorToEnd( )                   |         |Moves the cursor to the end of the path.
<nobr>![alt text][sh]<nobr>[LPathFollower]:MoveCursor( [Number] distance )      |         |Moves to cursor to the said distance ahead.
<nobr>![alt text][sh]<nobr>[LPathFollower]:MoveCursorTo( [Number] distance )    |         |Moves the cursor to said distance.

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
[LPathFollower]: LPathFollower