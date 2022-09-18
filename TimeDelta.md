[TimeDelta] is a simple object to hold the duration of time.

It supports +(addition), -(subtraction), * (multiplication), / (division), and ^(exponents); other [Number]'s or [TimeDelta]'s. <br>
[TimeDelta] objects can also be compared with each other.
```Lua
if( [TimeDelta] > [TimeDelta] ) then print("The first TimeDelta is larger") end
if( [TimeDelta] == [TimeDelta] ) then print("The two TimeDelta are the same") end
if( [TimeDelta] < [TimeDelta] ) then print("The first TimeDelta is smaller") end
```

[TimeDelta] will also format the time when using [tostring](https://wiki.facepunch.com/gmod/Global.tostring)( [TimeDelta] ). <br>
```Lua
print( "Time: " .. NikNaks.TimeDelta( 176520 ) ) -> "Time: 2 days, 1 hour and 2 minutes"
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
> **Note:** Year, Decade and Century variables are rounded and will not count leap-years. You would have to parse in the two dates using [DateTime] and compare to get the correct variables;
> ```Lua
> print("Time until 2033: " .. NikNaks.DateTime( ):TimeUntil( NikNaks.DateTime("2033") )) -> "Time until 2033: 10 years, 107 days, 9 hours and 53 seconds"
> ```

</details>
<details open><summary><h3 id="header">TimeDelta Functions</h2></summary>

|Returns | Functions | Description |
|--------|-----------|-------------|
[Table]|[TimeDelta]:Totable()| Formats the time into a table with key-values matching the highest value.
[Bool]|[TimeDelta]:IsPositive()| Returns true if the duration of time is positive.
[Bool]|[TimeDelta]:IsNegative()| Returns true if the duration of time is negative.
[self]|[TimeDelta]:AddMiliseconds( [Number]&nbsp;miliseconds)| Adds the given miliseconds.
[self]|[TimeDelta]:AddSeconds( [Number]&nbsp;seconds)| Adds the given seconds.
[self]|[TimeDelta]:AddMinutes( [Number]&nbsp;minutes)| Adds the given minutes.
[self]|[TimeDelta]:AddHours( [Number]&nbsp;hours)| Adds the given hours.
[self]|[TimeDelta]:AddDays( [Number]&nbsp;days)| Adds the given days.
[self]|[TimeDelta]:AddWeeks( [Number]&nbsp;weeks)| Adds the given weeks.
[self]|[TimeDelta]:AddYears( [Number]&nbsp;years)| Adds the given years.
[self]|[TimeDelta]:AddDecades( [Number]&nbsp;decades)| Adds the given decades.
[self]|[TimeDelta]:AddCenturies( [Number]&nbsp;centuries)| Adds the given centuries.
[self]|[TimeDelta]:RemoveMiliseconds( [Number]&nbsp;miliseconds)| Removes the given miliseconds.
[self]|[TimeDelta]:RemoveSeconds( [Number]&nbsp;seconds)| Removes the given seconds.
[self]|[TimeDelta]:RemoveMinutes( [Number]&nbsp;minutes)| Removes the given minutes.
[self]|[TimeDelta]:RemoveHours( [Number]&nbsp;hours)| Removes the given hours.
[self]|[TimeDelta]:RemoveDays( [Number]&nbsp;days)| Removes the given days.
[self]|[TimeDelta]:RemoveWeeks( [Number]&nbsp;weeks)| Removes the given weeks.
[self]|[TimeDelta]:RemoveYears( [Number]&nbsp;years)| Removes the given years.
[self]|[TimeDelta]:RemoveDecades( [Number]&nbsp;decades)| Removes the given decades.
[self]|[TimeDelta]:RemoveCenturies( [Number]&nbsp;centuries)| Removes the given centuries.
[Number]|[TimeDelta]:GetMiliseconds( [Number]&nbsp;miliseconds)| Returns the time as miliseconds.
[Number]|[TimeDelta]:GetSeconds( [Number]&nbsp;seconds)| Returns the time as seconds.
[Number]|[TimeDelta]:GetMinutes( [Number]&nbsp;minutes)| Returns the time as minutes.
[Number]|[TimeDelta]:GetHours( [Number]&nbsp;hours)| Returns the time as hours.
[Number]|[TimeDelta]:GetDays( [Number]&nbsp;days)| Returns the time as days.
[Number]|[TimeDelta]:GetWeeks( [Number]&nbsp;weeks)| Returns the time as weeks.
[Number]|[TimeDelta]:GetYears( [Number]&nbsp;years)| Returns the time as years.
[Number]|[TimeDelta]:GetDecades( [Number]&nbsp;decades)| Returns the time as decades.
[Number]|[TimeDelta]:GetCenturies( [Number]&nbsp;centuries)| Returns the time as centuries.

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