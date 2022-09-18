[TimeDelta] is a simple object to hold the duration of time.

It supports +(addition), -(subtraction), * (multiplication), / (division), and ^(exponentiation) other [Number]'s or [TimeDelta]'s <br>
[TimeDelta] will also format the time when using tostring( [TimeDelta] ). <br>
```Lua
print( NikNaks.TimeDelta( 176520 ) ) -> "2 days, 1 hour and 2 minutes"
```

<details open><summary><h3 id="header">TimeDelta</h2></summary>

|Returns | Functions | Description |
|--------|-----------|-------------|
[TimeDelta]|NikNaks.TimeDelta( [Number] seconds )| Returns a timedelta object.

</details>
<details><summary><h3 id="header">TimeDelta Variables</h2></summary>

- `NikNaks.TimeDelta.Milisecond` = 0.001
- `NikNaks.TimeDelta.Second` = 1
- `NikNaks.TimeDelta.Minute` = 60
- `NikNaks.TimeDelta.Hour` = 3600
- `NikNaks.TimeDelta.Day` = 86400
- `NikNaks.TimeDelta.Week` = 604800
- `NikNaks.TimeDelta.Year` = 31535965
- `NikNaks.TimeDelta.Decade` = 315359654
- `NikNaks.TimeDelta.Century` = 3153596543
> **Note:** Year, Decade and Century variables are rounded and will not count leap-years. You would have to parse in the two dates using [DateTime] and compare to get the correct variables.

</details>
<details open><summary><h3 id="header">TimeDelta Functions</h2></summary>

|Returns | Functions | Description |
|--------|-----------|-------------|
[Table]|[TimeDelta]:Totable()| Formats the time into a table with key-values matching the highest value.
[Bool]|[TimeDelta]:IsPositive()| Returns true if the duration of time is positive.
[Bool]|[TimeDelta]:IsNegative()| Returns true if the duration of time is negative.
[self]|[TimeDelta]:AddMiliseconds( [Number] miliseconds)| Adds the given miliseconds.
[self]|[TimeDelta]:AddSeconds( [Number] seconds)| Adds the given seconds.
[self]|[TimeDelta]:AddMinutes( [Number] minutes)| Adds the given minutes.
[self]|[TimeDelta]:AddHours( [Number] hours)| Adds the given hours.
[self]|[TimeDelta]:AddDays( [Number] days)| Adds the given days.
[self]|[TimeDelta]:AddWeeks( [Number] weeks)| Adds the given weeks.
[self]|[TimeDelta]:AddYears( [Number] years)| Adds the given years.
[self]|[TimeDelta]:AddDecades( [Number] decades)| Adds the given decades.
[self]|[TimeDelta]:AddCenturies( [Number] centuries)| Adds the given centuries.
[self]|[TimeDelta]:RemoveMiliseconds( [Number] miliseconds)| Removes the given miliseconds.
[self]|[TimeDelta]:RemoveSeconds( [Number] seconds)| Removes the given seconds.
[self]|[TimeDelta]:RemoveMinutes( [Number] minutes)| Removes the given minutes.
[self]|[TimeDelta]:RemoveHours( [Number] hours)| Removes the given hours.
[self]|[TimeDelta]:RemoveDays( [Number] days)| Removes the given days.
[self]|[TimeDelta]:RemoveWeeks( [Number] weeks)| Removes the given weeks.
[self]|[TimeDelta]:RemoveYears( [Number] years)| Removes the given years.
[self]|[TimeDelta]:RemoveDecades( [Number] decades)| Removes the given decades.
[self]|[TimeDelta]:RemoveCenturies( [Number] centuries)| Removes the given centuries.
[Number]|[TimeDelta]:GetMiliseconds( [Number] miliseconds)| Returns the time as miliseconds.
[Number]|[TimeDelta]:GetSeconds( [Number] seconds)| Returns the time as seconds.
[Number]|[TimeDelta]:GetMinutes( [Number] minutes)| Returns the time as minutes.
[Number]|[TimeDelta]:GetHours( [Number] hours)| Returns the time as hours.
[Number]|[TimeDelta]:GetDays( [Number] days)| Returns the time as days.
[Number]|[TimeDelta]:GetWeeks( [Number] weeks)| Returns the time as weeks.
[Number]|[TimeDelta]:GetYears( [Number] years)| Returns the time as years.
[Number]|[TimeDelta]:GetDecades( [Number] decades)| Returns the time as decades.
[Number]|[TimeDelta]:GetCenturies( [Number] centuries)| Returns the time as centuries.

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