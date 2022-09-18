Some simple date functions:

|Returns | Functions | Description |
|--------|-----------|-------------|
|[Number]|NikNaks.DateTime.DaysInMonth( [Number] month, [Number] year )| Returns the days in the given month.
|[Bool]|NikNaks.DateTime.IsLeapYear( [Number] year )| Returns true if the given year is a leap-year.
|[Table]|NikNaks.DateTime.Calender( [Number] year )|Returns a table-structure with ["year"] and ["month"] as variables.

<br>

<details open><summary><h3 id="header">DateTime</h2></summary>

[DateTime] is a simple object structure that allows you to manipulate date and time with a few simple functions.<br>

|Returns | Functions | Description |
|--------|-----------|-------------|
|[DateTime](https://github.com/Nak2/NikNaks/wiki/DateTime)[?](https://github.com/Nak2/NikNaks/wiki/Optional-Parameters)|NikNaks.DateTime.Get( [Number](https://wiki.facepunch.com/gmod/number)[?](https://github.com/Nak2/NikNaks/wiki/Optional-Parameters) / [String](https://wiki.facepunch.com/gmod/string)[?](https://github.com/Nak2/NikNaks/wiki/Optional-Parameters) / [TimeDelta](https://github.com/Nak2/NikNaks/wiki/TimeDelta)[?](https://github.com/Nak2/NikNaks/wiki/Optional-Parameters) / [DateTime](https://github.com/Nak2/NikNaks/wiki/DateTime-and-Date-Functions)[?](https://github.com/Nak2/NikNaks/wiki/Optional-Parameters) var )|Returns a [DateTime] object matching the given [Unix Time], matching the given [String] using the ISO-standard, [TimeDelta] from the current time or copy the [DateTime] given.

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

</details>
<details open><summary><h3 id="header">DateTime Functions</h2></summary>

|Returns | Functions | Description |
|--------|-----------|-------------|
|[TimeDelta]|[DateTime]:TimeUntil( [Number](https://wiki.facepunch.com/gmod/number)[?](https://github.com/Nak2/NikNaks/wiki/Optional-Parameters)/[String](https://wiki.facepunch.com/gmod/string)[?](https://github.com/Nak2/NikNaks/wiki/Optional-Parameters)/[DateTime]()[?](https://github.com/Nak2/NikNaks/wiki/Optional-Parameters) var )| Returns the [TimeDelta] object until the given date. If no variable is given, it will use the current time.
|[String]/[Table]|[DateTime]:ToDate( [String] format )| Returns the date/time as a formatted string or in a table. <br>See: https://wiki.facepunch.com/gmod/os.date
|[Number]|[DateTime]:GetUnix()| Returns [Unix Time] as a [Number].

DateTime objects can also be added or subtracted with unix-numbers or another DateTime.
```Lua
[DateTime] = [DateTime] - 86400 // Returns a new DateTime object that are 24 hours behind.
[DateTime] = [DateTime] + NikNaks.TimeDelta.Hour // Returns a new DateTime object that is 1hour ahead.
[TimeDelta] = [DateTime] - [DateTime] // Returns a [TimeDelta] object between the two DateTimes.
```

DateTime objects can also be compared with each other.
```Lua
if( [DateTime] > [DateTime] ) then print("The first DateTime is newer") end
if( [DateTime] == [DateTime] ) then print("The two DateTime is the same") end
if( [DateTime] < [DateTime] ) then print("The first DateTime is older") end
```

</details>
<details><summary><h3 id="header">DateTime Variables</h2></summary>

Variable Names
- `NikNaks.DateTime.day` A variable with the current day.
- `NikNaks.DateTime.month` A variable with the current month.
- `NikNaks.DateTime.year` A variable with the current year.
- `NikNaks.DateTime.yesterday` A variable returning the [DateTime] 24hours behind.
- `NikNaks.DateTime.now` / `NikNaks.DateTime.today` A variable returning the current [DateTime].
- `NikNaks.DateTime.tomorrow` A variable returning the [DateTime] 24 hours ahead.

</details>


[Unix Time]: https://en.wikipedia.org/wiki/Unix_time
[DateTime]: https://github.com/Nak2/NikNaks/wiki/DateTime-and-Date-Function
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
[TimeDelta]: https://github.com/Nak2/NikNaks/wiki/TimeDelta