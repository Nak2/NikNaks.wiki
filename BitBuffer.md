BitBuffers are written in pure Lua, similar to file-objects and store their data in a 32-bit number-array.
They offer up to 80x the speed of regular file I/O operations, supports non-byte integers, Float, Double, has multiple additional features and can read/write at the same time.

|Returns | Functions | Description |
|--------|-----------|-------------|
|[BitBuffer]|NikNaks.BitBuffer(&nbsp;[String](https://wiki.facepunch.com/gmod/string)[?](https://github.com/Nak2/NikNaks/wiki/Optional-Parameters) /[Table](https://wiki.facepunch.com/gmod/table)[?](https://github.com/Nak2/NikNaks/wiki/Optional-Parameters) data, [Bool](Bool)[?](https://github.com/Nak2/NikNaks/wiki/Optional-Parameters) little_endian&nbsp;)|Creates a new BitBuffer. <br>Can be given a Data-[String] or a [Table] with 32bit numbers. By default it will be little_endian.|
|[BitBuffer]|NikNaks.BitBuffer.OpenFile(&nbsp;[String] fileName, [String](String)[?](https://github.com/Nak2/NikNaks/wiki/Optional-Parameters) gamePath, [Bool](Bool)[?](https://github.com/Nak2/NikNaks/wiki/Optional-Parameters) lzma, [Bool](Bool)[?](https://github.com/Nak2/NikNaks/wiki/Optional-Parameters) little_endian&nbsp;)|Same as file.Open, but returns it as a bitbuffer. little_endian is true by default.|
|[Number]|NikNaks.BitBuffer.StringToInt(&nbsp;[String] str&nbsp;)|Takes a string of 1-4 charectors and converts it into a Little-Endian int|
|[String]|NikNaks.BitBuffer.IntToString(&nbsp;[Number] int&nbsp;)|Takes an Little-Endian number and converts it into a 4 char-string|

#### Bitbuffer Functions:
|Returns | Functions | Description |
|--------|-----------|-------------|
|[Number]|[BitBuffer]:Tell()|Returns the size of the [BitBuffer]|
|[self]|[BitBuffer]:Seek(&nbsp;[Number] num&nbsp;)|Sets the pointer to the given position in bits.|
|[self]|[BitBuffer]:Skip(&nbsp;[Number] int&nbsp;)|Skips the pointer the given bits forward.|
|[Bool]|[BitBuffer]:Clear()|Removes all data from the buffer.|
|[Bool]|[BitBuffer]:EndOfData()|Returns true if we've reached the end of the buffer.|
|[Bool]|[BitBuffer]:IsLittleEndian()|Returns true if the buffer is [little endian](https://en.wikipedia.org/wiki/Endianness).|
|[Bool]|[BitBuffer]:IsBigEndian()|Returns true if the buffer is [big endian](https://en.wikipedia.org/wiki/Endianness).|
|[self]|[BitBuffer]:SetLittleEndian()|Sets the buffer to [little endian](https://en.wikipedia.org/wiki/Endianness).|
|[self]|[BitBuffer]:SetBigEndian()|Sets the buffer to [big endian](https://en.wikipedia.org/wiki/Endianness).|
||[BitBuffer]:Debug()|Prints the data to the console.|

#### Bitbuffer Bits:
|Returns | Functions | Description |
|--------|-----------|-------------|
|[self]|[BitBuffer]:WriteUInt(&nbsp;[Number] int,[Number] bits&nbsp;)|Writes an unsigned int|
|[Number]|[BitBuffer]:ReadUInt(&nbsp;[Number] bits&nbsp;)|Reads an unsigned int|
|[self]|[BitBuffer]:WriteInt(&nbsp;[Number] int,[Number] bits&nbsp;)|Writes a signed int|
|[Number]|[BitBuffer]:ReadInt(&nbsp;[Number] bits&nbsp;)|Reads a signed int|

#### Bitbuffer Integers:
|Returns | Functions | Description |
|--------|-----------|-------------|
|[self]|[BitBuffer]:WriteLong(&nbsp;[Number] num&nbsp;)|Writes a 4 byte number ( -2147483648 to 2147483647 )|
|[Number]|[BitBuffer]:ReadLong()|Reads a 4 byte number ( -2147483648 to 2147483647 )|
|[self]|[BitBuffer]:WriteShort(&nbsp;[Number] num&nbsp;)|Writes a 2 byte number ( -32768 to 32767 )|
|[Number]|[BitBuffer]:ReadShort()|Reads an 2 byte number ( -32768 to 32767 )|
|[self]|[BitBuffer]:WriteSignedByte(&nbsp;[Number] byte&nbsp;)|Writes a signed byte ( -128 to 127 )|
|[Number]|[BitBuffer]:ReadSignedByte()|Reads a signed byte ( -128 to 127 )|
|[self]|[BitBuffer]:WriteULong(&nbsp;[Number] num&nbsp;)|Writes an unsigned 4 byte number ( 0 to 4294967295 )|
|[Number]|[BitBuffer]:ReadULong()|Reads an unsigned 4 byte number ( 0 to 4294967295 )|
|[self]|[BitBuffer]:WriteUShort(&nbsp;[Number] num&nbsp;)|Writes an unsigned 2 byte number ( 0 to 65535 )|
|[Number]|[BitBuffer]:ReadUShort()|Reads an unsigned 2 byte number ( 0 to 65535 )|
|[self]|[BitBuffer]:WriteByte(&nbsp;[Number] byte&nbsp;)|Writes a byte ( 0 to 255 )|
|[Number]|[BitBuffer]:ReadByte()|Reads a byte ( 0 to 255 )|
|[self]|[BitBuffer]:WriteNibble(&nbsp;[Number] num&nbsp;)|Writes a 4 bit unsigned number ( 0 to 15 )|
|[Number]|[BitBuffer]:ReadNibble()|Reads a 4 bit unsigned number ( 0 to 15 )|
|[self]|[BitBuffer]:WriteSnort(&nbsp;[Number] num&nbsp;)|Writes a 2 bit unsigned number ( 0 to 3 )|
|[Number]|[BitBuffer]:ReadSnort()|Reads a 2 bit unsigned number ( 0 to 3 )|

#### BitBuffer Floats/Doubles:
|Returns | Functions | Description |
|--------|-----------|-------------|
|[self]|[BitBuffer]:WriteFloat(&nbsp;[Number] num&nbsp;)|Writes an IEEE 754 float|
|[Number]|[BitBuffer]:ReadFloat()|Reads an IEEE 754 float|
|[self]|[BitBuffer]:WriteDouble(&nbsp;[Number] num&nbsp;)|Writes an IEEE 754 double|
|[Number]|[BitBuffer]:ReadDouble()|Reads an IEEE 754 double|

#### BitBuffer Types:
|Returns | Functions | Description |
|--------|-----------|-------------|
|[self]|[BitBuffer]:WriteBoolean(&nbsp;[Bool] bool&nbsp;)|Writes a boolean|
|[Bool]|[BitBuffer]:ReadBoolean()|Reads a boolean|
|[self]|[BitBuffer]:WriteVector(&nbsp;[Vector] vector&nbsp;)|Writes a vector|
|[Vector]|[BitBuffer]:ReadVector()|Reads a vector|
|[self]|[BitBuffer]:WriteString(&nbsp;[String] str&nbsp;)|Writes a string. Max string length: 65535|
|[String]|[BitBuffer]:ReadString()|Reads a string. Max string length: 65535|
|[self]|[BitBuffer]:WriteAngle(&nbsp;[Angle] angle&nbsp;)|Writes an angle|
|[Angle]|[BitBuffer]:ReadAngle()|Reads an angle|
|[self]|[BitBuffer]:WriteColor(&nbsp;[Color] color&nbsp;)|Writes a 32bit color|
|[Color]|[BitBuffer]:ReadColor()|Reads a 32bit color|
|[self]|[BitBuffer]:WriteTable(&nbsp;[Table] tab&nbsp;)|Writes a table|
|[Table]|[BitBuffer]:ReadTable()|Reads a table|
|[self]|[BitBuffer]:WriteType(&nbsp;[any] obj&nbsp;)|Writes a type using a byte as TYPE_ID.|
|[any]|[BitBuffer]:ReadType()|Reads a type using a byte as TYPE_ID.|
|[self]|[BitBuffer]:WriteStringNull(&nbsp;[String] str&nbsp;)|Writes a string using a nullbyte at the end. Note: Will remove all nullbytes given.|
|[String]|[BitBuffer]:ReadStringNull(&nbsp;[Number](Number)[?](https://github.com/Nak2/NikNaks/wiki/Optional-Parameters) maxLength&nbsp;)|Reads a string using a nullbyte at the end. Note: ReadStringNull is a bit slower than ReadString.|

#### BitBuffer Net functions:
|Returns | Functions | Description |
|--------|-----------|-------------|
|[BitBuffer]|NikNaks.BitBuffer.FromNet(&nbsp;[Number] bits&nbsp;)|Reads the bits from [net library] and returns it as a [BitBuffer].|
|[Number]|NikNaks.BitBuffer.ToNet(&nbsp;[BitBuffer] buffer&nbsp;)|Writes the [BitBuffer] to the [net library] and returns the amount of bits it wrote.|
|[self]|[BitBuffer]:ReadFromNet(&nbsp;[Number] bits&nbsp;)|Reads the bits from [net library] and returns self.|
|[Number]|[BitBuffer]:WriteToNet()|Writes the [BitBuffer] to the [net library] and returns the amount of bits it wrote.|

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
[BitBuffer]: https://github.com/Nak2/NikNaks/wiki/Bitbuffer
[?]: https://github.com/Nak2/NikNaks/wiki/Getting-started
[any]: https://wiki.facepunch.com/gmod/any
[net library]: https://wiki.facepunch.com/gmod/net
[self]: https://github.com/Nak2/NikNaks/wiki/Returning-self