### Parameters

Parameters ending with a question-mark are optional. They can be replaced a [nil](https://wiki.facepunch.com/gmod/nil) or left empty.

|Returns | Functions | Description |
|--------|-----------|-------------|
|        |ExampleFuncton( [Number](https://wiki.facepunch.com/gmod/number)[?](https://github.com/Nak2/NikNaks/wiki/Optional-Parameters) a, [Number](https://wiki.facepunch.com/gmod/number)[?](https://github.com/Nak2/NikNaks/wiki/Optional-Parameters) b )| A function with 2 optional parameters.
```Lua
function ExampleFuncton( a, b )
	print(a or "nil", b or "nil")
end
TestFunction( "a", "b" )	->	"a	b"
TestFunction( nil, "b" )	->	"nil	b"
TestFunction( "a" )		->	"a	nil"
```

-------
### Return

Return variables ending with a question-mark, can also be returned as a [nil](https://wiki.facepunch.com/gmod/nil) instead.
|Returns | Functions | Description |
|--------|-----------|-------------|
|[Number](https://wiki.facepunch.com/gmod/number)[?](https://github.com/Nak2/NikNaks/wiki/Optional-Parameters)|ExampleFuncton()|A function that has a chance to return nothing|
```Lua
function ExampleFuncton()
	if( math.random(1,3) > 2 ) then return 1 end
end

print(TestFunction())	->	nil
print(TestFunction())	->	1
print(TestFunction())	->	1
print(TestFunction())	->	nil
print(TestFunction())	->	nil
```


[Number]: https://wiki.facepunch.com/gmod/number


