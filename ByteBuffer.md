## <a name="ByteBuffer">ByteBuffer
ByteBuffers are written in pure Lua, similar to file-objects and store their data in a 32-bit number-array. <br>
They offer up to 80x the speed of regular file I/O operations and has multiple additional features and can read/write at the same time.

> ***Note:** ByteBuffers are generally slower regarding strings. They're therefore best utilized for parsing data.



|Functions                                                                      | Returns     | Description |
|-------------------------------------------------------------------------------|-------|-----------------|
<nobr>![alt text][sh]<nobr>ByteBuffer( [String]&nbsp;data&nbsp;=&nbsp;[nil] )             |[ByteBuffer]|Creates a string buffer.
<nobr>![alt text][sh]<nobr>ByteBuffer.Create( [String]&nbsp;data&nbsp;=&nbsp;[nil] )             |[ByteBuffer]|Creates a string buffer.
<nobr>![alt text][sh]<nobr>ByteBuffer.OpenFile( [String]&nbsp;fileName, [String]&nbsp;gamePath, [Boolean]&nbsp;lzma )|[ByteBuffer]|Same as file.Open, but returns it as a bytebuffer.
<nobr>![alt text][sh]<nobr>ByteBuffer.IntToString( [Number]&nbsp;int, [Number]&nbsp;bytes )|[String] |Converts an int into into a string.
<nobr>![alt text][sh]<nobr>ByteBuffer.StringToInt( [String]&nbsp;str )          |[Number] |Converts a max 4 char string into an int.

|ByteBuffer functions                                                           |Returns| Description     |
|-------------------------------------------------------------------------------|-------|-----------------|
<nobr>![alt text][sh]<nobr>[ByteBuffer]:Write( [String]&nbsp;data )             |       |Write data
<nobr>![alt text][sh]<nobr>[ByteBuffer]:Read( [Number]&nbsp;length )            |[String] |Read Data / String
<nobr>![alt text][sh]<nobr>[ByteBuffer]:Size()                                  |[Number] |Returns the size of data.
<nobr>![alt text][sh]<nobr>[ByteBuffer]:Tell( [Boolean]&nbsp;useWTeller&nbsp;=&nbsp;false )        |[Number] |Returns the position of the teller / writter.
<nobr>![alt text][sh]<nobr>[ByteBuffer]:EndOfData()                             |[Boolean]|Returns true if we reached the end of the data.
<nobr>![alt text][sh]<nobr>[ByteBuffer]:Seek( [Number]&nbsp;pos, [Boolean]&nbsp;useWTeller&nbsp;=&nbsp;false )|self|
<nobr>![alt text][sh]<nobr>[ByteBuffer]:Skip( [Number]&nbsp;amount )            |self     |Skips x amount of bytes for the teller.
<nobr>![alt text][sh]<nobr>[ByteBuffer]:SaveToFile( [String]&nbsp;fileName, [Boolean]&nbsp;lzma&nbsp;=&nbsp;false )|[Boolean]|Saves the buffer to a file within the data folder and returns true if successful.

<details><summary>List of Signed Number functions</summary>

|ByteBuffer Signed functions                                                    |Returns| Description     |
|-------------------------------------------------------------------------------|-------|-----------------|
<nobr>![alt text][sh]<nobr>[ByteBuffer]:WriteLong( [Number]&nbsp;int32 )        |       |Writes a 32bit number (-2147483648, 2147483647)
<nobr>![alt text][sh]<nobr>[ByteBuffer]:ReadLong()                              |[Number] |Reads a signed 32bit number
<nobr>![alt text][sh]<nobr>[ByteBuffer]:WriteShort( [Number]&nbsp;int16 )       |       |Writes a 16bit number (-32768, 32767)
<nobr>![alt text][sh]<nobr>[ByteBuffer]:ReadShort()                             |[Number] |Reads a 16bit number.
<nobr>![alt text][sh]<nobr>[ByteBuffer]:WriteSignedByte( [Number]&nbsp;number ) |       |Writes a 8bit number. ( -128 to 127 )
<nobr>![alt text][sh]<nobr>[ByteBuffer]:ReadSignedByte()                        |[Number] |Reads a 8bit number )
</details>

<details><summary>List of Unsigned Number functions</summary>

|ByteBuffer Unsigned functions                                                  |Returns| Description   |
|-------------------------------------------------------------------------------|-------|-----------------|
<nobr>![alt text][sh]<nobr>[ByteBuffer]:WriteULong( [Number]&nbsp;int32 )       |       | Writes a 32bit number (0, 4294967295)
<nobr>![alt text][sh]<nobr>[ByteBuffer]:ReadULong()                             |[Number] |Reads a 32bit number
<nobr>![alt text][sh]<nobr>[ByteBuffer]:WriteUShort( [Number]&nbsp;int16 )      |       |Writes a 16bit number. (0, 65535)
<nobr>![alt text][sh]<nobr>[ByteBuffer]:ReadUShort()                            |[Number] |Reads a 16bit number.
<nobr>![alt text][sh]<nobr>[ByteBuffer]:WriteByte( [Number]&nbsp;byte )         |       |Writes a 8 bit number (0, 255)
<nobr>![alt text][sh]<nobr>[ByteBuffer]:ReadByte()                              |[Number] |Reads byte
<nobr>![alt text][sh]<nobr>[ByteBuffer]:WriteNibble( [Number]&nbsp;int4, [Number]&nbsp;int4_2 )|       |Writes two 4bit nibbles. (0, 15).
<nobr>![alt text][sh]<nobr>[ByteBuffer]:ReadNibble()                            |[Number], [Number] |Reads two 4bit nibbles.
<nobr>![alt text][sh]<nobr>[ByteBuffer]:WriteSnort( [Number]&nbsp;2bit, [Number]&nbsp;2bit, [Number]&nbsp;2bit, [Number]&nbsp;2bit )|       |Writes 4 2bits. (0, 3)
<nobr>![alt text][sh]<nobr>[ByteBuffer]:ReadSnort()                             |[Number], [Number], [Number], [Number] |Reads 4 snorts
</details>

<details><summary>List of Structure functions</summary>

|ByteBuffer Structure functions                                                 |Returns| Description   |
|-------------------------------------------------------------------------------|-------|-----------------|
<nobr>![alt text][sh]<nobr>[ByteBuffer]:WriteBool( [Boolean]&nbsp;bool )        |       |Writes a boolean ( Takes up to 1 byte )
<nobr>![alt text][sh]<nobr>[ByteBuffer]:ReadBool()                              |[Boolean]|Reads a boolean
<nobr>![alt text][sh]<nobr>[ByteBuffer]:WriteFloat( [Number]&nbsp;number )      |       |Writes a float-number
<nobr>![alt text][sh]<nobr>[ByteBuffer]:ReadFloat()                             |[Number]|Reads a float
<nobr>![alt text][sh]<nobr>[ByteBuffer]:WriteString( [String]&nbsp;string )        |       | Writes a string, using the first two bytes to store the length.
<nobr>![alt text][sh]<nobr>[ByteBuffer]:ReadString()                            |[String] |Reads a string
<nobr>![alt text][sh]<nobr>[ByteBuffer]:WriteVector( [Vector]&nbsp;vector )     |       |Writes a vector
<nobr>![alt text][sh]<nobr>[ByteBuffer]:ReadVector()                            |[Vector] |Reads a vector
<nobr>![alt text][sh]<nobr>[ByteBuffer]:WriteAngle( [Angle]&nbsp;angle )        |       |Writes an angle
<nobr>![alt text][sh]<nobr>[ByteBuffer]:ReadAngle()                             |[Angle]  |Reads an angle
<nobr>![alt text][sh]<nobr>[ByteBuffer]:WriteColor( [Color]&nbsp;color )        |       |Writes a 32bit color
<nobr>![alt text][sh]<nobr>[ByteBuffer]:ReadColor()                             |[Color]  |Reads a 32bit color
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
[ByteBuffer]: ByteBuffer