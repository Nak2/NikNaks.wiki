# Welcome to the NikNaks wiki!

All code and functions within the library are ![alt text][sh]Shared and therefore works on both the ![alt text][sv]Server and ![alt text][cl]Client.<br>
> ***Note:** Some data might deviate, if the files are different. I.e. .lmp (Lump Files) files will not be send to the ![alt text][cl]Client.

### Load Order
-----------------
NikNak's by default tries to be first addon loaded, by being in the front of the loading-order. <br>
Here are two examples on how to detect NikNaks and to check if it is loaded:
```Lua
-- Makes sure NikNaks is loaded, and throws an error if it can't find the files.
if not NikNaks then
	if file.Exists( "lua/autorun/!!niknaks_autorun.lua" , "GAME" ) then
    	include( "autorun/!!niknaks_autorun.lua" )
    else
    	error( "This addon requires NikNaks to run!" )
    end	
end
```
```Lua
-- Throws an error if NikNaks isn't loaded.
asset(NikNaks, "This addon requires NikNaks to run!" )
```
### New Features and Functions:
-------------------
* #### [ByteBuffer](ByteBuffer)
* #### [BSP Parser](BSP-Parser)
* * #### [StaticProps](Static-Props)
* #### [PathFinding](PathFinding)
* * #### [LPathFollower](LPathFollower)
* * #### [NodeGraph](NodeGraph)
* * #### NNN ( NikNaks Navigation )
* #### Extended functions


[sv]: https://i.imgur.com/ms7VOvb.png "Server"
[sh]: https://i.imgur.com/OEu9WCI.png "Shared"
[cl]: https://i.imgur.com/Ob2t9EU.png "Client"