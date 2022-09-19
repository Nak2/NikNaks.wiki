Functions returning [self] is a method known as [method chaining](https://en.wikipedia.org/wiki/Method_chaining). A common syntax that allow you to chain functions together in a single statement, without requiring any variables to store the output.

An example is how you can chain the [BitBuffer]'s write functions:
```Lua
local buffer = NikNaks.BitBuffer():WriteFloat(1234):WriteLong(1234):WriteSnort(2):Seek(0)
```
> The script above will create a bitbuffer and write a float, long and snort variables and then reset the pointer to 0.


[BitBuffer]: https://github.com/Nak2/NikNaks/wiki/Bitbuffer
[self]: https://github.com/Nak2/NikNaks/wiki/Returning-self