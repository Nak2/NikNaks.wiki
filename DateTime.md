DateTime is an object that allows you to manipulate date and time with simple functions.

|Returns | Functions | Description |
|--------|-----------|-------------|
|[Number]|NikNaks.DateTime.DaysInMonth( [Number] month, [Number] year )| Returns the days in the given month.
|[Bool]|NikNaks.DateTime.IsLeapYear( [Number] year )| Returns true if the year is a leap-year.
|[Table]|NikNaks.DateTime.Calender( [Number] year )|Returns a table-structure with ["year"] and ["month"] as variables.

<br>

|Returns | Functions | Description |
|--------|-----------|-------------|
|[DateTime](https://github.com/Nak2/NikNaks/wiki/DateTime)[?](https://github.com/Nak2/NikNaks/wiki/Optional-Parameters)|NikNaks.DateTime.Get( [Number](https://wiki.facepunch.com/gmod/number)[?](https://github.com/Nak2/NikNaks/wiki/Optional-Parameters)/[String](https://wiki.facepunch.com/gmod/string)[?](https://github.com/Nak2/NikNaks/wiki/Optional-Parameters)/[DateTime]()[?](https://github.com/Nak2/NikNaks/wiki/Optional-Parameters) var )|Returns a [DateTime] object matching the given [Unix Time], matching the given [String] using the ISO-standard or copy the [DateTime] given.

Examples on supported DataTime String-Formats:
```Lua
"Sun, 01 Sep 2022 00:12:00"
"September 01, 2022 12:12 AM"
"2022-09-01T00:12:00+02:00"
"2022/09/1"
"2022-09-01T07:12:00-5:00"
"2022-09-01 02:12:00Z"
"Thu, 01 Sep 2022 00:12:00"
```

<br>

|Returns | Functions | Description |
|--------|-----------|-------------|
|[Number]|[DateTime]:TimeUntil( [Number](https://wiki.facepunch.com/gmod/number)[?](https://github.com/Nak2/NikNaks/wiki/Optional-Parameters)/[String](https://wiki.facepunch.com/gmod/string)[?](https://github.com/Nak2/NikNaks/wiki/Optional-Parameters)/[DateTime]()[?](https://github.com/Nak2/NikNaks/wiki/Optional-Parameters) var )| Returns the seconds ([Unix Time]) until the given date.
|[String]/[Table]|[DateTime]:ToDate( [String] format )| Returns the date/time as a formatted string or in a table. <br>See: https://wiki.facepunch.com/gmod/os.date
|[Number]|[DateTime]:GetUnix()| Returns [Unix Time] as a [Number].

DateTime objects can also be added or subtracted with unix-numbers.
```Lua
[DateTime] = [DateTime] - 86400 // Returns a new DateTime object that are 24 hours behind
[DateTime] = [DateTime] + NikNaks.TimeDelta.Hour // Returns a new DateTime object that is 1hour ahead
[DateTime] = [DateTime] + [DateTime] // Returns a new DateTime object that is the delta between the two DateTimes ahead.
```

DateTime objects can also be compared with each other.
```Lua
if( [DateTime] > [DateTime] ) then print("The first DateTime is newer") end
if( [DateTime] == [DateTime] ) then print("The two DateTime is the same") end
if( [DateTime] < [DateTime] ) then print("The first DateTime is older") end
```


Variable Names
- `NikNaks.DateTime.day` A variable with the current day.
- `NikNaks.DateTime.month` A variable with the current month.
- `NikNaks.DateTime.year` A variable with the current year.
- `NikNaks.DateTime.yesterday` A variable returning the [DateTime] 24hours behind.
- `NikNaks.DateTime.now` / `NikNaks.DateTime.today` A variable returning the current [DateTime].
- `NikNaks.DateTime.tomorrow` A variable returning the [DateTime] 24 hours ahead.

[Unix Time]: https://en.wikipedia.org/wiki/Unix_time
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
[any]: https://wiki.facepunch.com/gmod/any
[net library]: https://wiki.facepunch.com/gmod/net
[self]: https://github.com/Nak2/NikNaks/wiki/Returning-self
[DateTime]: https://github.com/Nak2/NikNaks/wiki/DateTime