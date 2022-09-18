# Welcome to the NikNaks wiki!
All code and functions within the library are ![alt text][sh] Shared and therefore works on both the ![alt text][sv] Server and ![alt text][cl] Client.<br>
> ***Note:** Some data might deviate, if the files are different. I.e. .lmp (Lump Files) files will not be send to the ![alt text][cl] Client.

### Load Order
-----------------
NikNak's is a module and therefore won't load by default. Addons need to use the "require" function to load NikNaks.<br>
You can read more about it here and how to get started: [Getting started](https://github.com/Nak2/NikNaks/wiki/Getting-started)

### New Features and Functions:
-------------------
- **[BitBuffer](BitBuffer)**
- **[BSP Parser](BSP-Parser)**
   - **[Lump Data](https://github.com/Nak2/NikNaks/wiki/BSP-Parser#bsp-lumpdata)**
   - **[Entity Data]**
   - **[Static Props](Static-Props)**
   - **[Skybox Data](https://github.com/Nak2/NikNaks/wiki/BSP-Parser#bsp-skybox-data)**
   - **[VisLeafs and Nodes](https://github.com/Nak2/NikNaks/wiki/BSP-Parser#bsp-visleafs--node-data)**
   - **[Cubemap Data](https://github.com/Nak2/NikNaks/wiki/BSP-Parser#bsp-cubemap-data)**
   - **[PVS and PAS](https://github.com/Nak2/NikNaks/wiki/PVS-and-PAS)**
- **[DateTime and Date-Functions](https://github.com/Nak2/NikNaks/wiki/DateTime-and-Date-Functions)**
- **[TimeDelta](https://github.com/Nak2/NikNaks/wiki/TimeDelta)**
- **PathFinding (Coming soon)**
  - **LPathFollower (Coming soon)**
  - **NodeGraph (Coming soon)**
  - **NikNav ( NikNaks Navigation ) on ToDo**
- **Extended functions (Coming soon)**

[Entity Data]: https://github.com/Nak2/NikNaks/wiki/Entity-Data


[sv]: https://i.imgur.com/ms7VOvb.png "Server"
[sh]: https://i.imgur.com/OEu9WCI.png "Shared"
[cl]: https://i.imgur.com/Ob2t9EU.png "Client"