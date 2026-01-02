<img src="../images/FrostysSnowglobeBanner.png"
	alt="Frosty's Snowglobe Banner"
	style="display: block; margin: 0 auto"/>
	
<img src="../images/FrostysSnowglobe.png"
	alt="Frosty's Snowglobe"
	style="display: block; margin: 0 auto"/>
	
To find the Elder Gnome, I used the websocket trick that I used in [IDORable Bistro](../ACTII/IDORableBistro.md).  When loading a scene, there's a websocket type called SET_ENTITIES that lists the positions of all NPCs.

<img src="../images/FrostysSnowglobeSetEntities.png"
	alt="SET_ENTITIES websocket"
	style="display: block; margin: 0 auto"/>

<img src="../images/FrostysSnowglobeElderGnome.png"
	alt="Elder Gnome"
	style="display: block; margin: 0 auto"/>

He's in the encampment near the train station. The gnome tells us about a code on the datacenter wall.  On the north wall, which we can maneuver to see with the q and e keys, we find some oddly colored bricks:

<img src="../images/FrostysSnowglobeBrickCode.png"
	alt="Brick Code"
	style="display: block; margin: 0 auto"/>

Treating these as bits, black being 0 and grey being 1, we come up with 

```
01101001 01101101 01100001 01101110 01101111 01001011
```


<img src="../images/FrostysSnowglobeimanoK.png"
	alt=imanoK"
	style="display: block; margin: 0 auto"/>

Which translates to imanoK.  Backwards, this is Konami, a famous video game cheat code which is entered by pressing up, up, down, down, left, right, left, right, b, a, start on a controller.  It's likely we'll need to use this backward somewhere.  

Entering the data center, and moving into the coordiors, we can see some rooms, but not the path to get to them.

<img src="../images/FrostysSnowglobeCooridors.png"
	alt="Cooridors"
	style="display: block; margin: 0 auto;
	width: 85%; height: auto"/>

We can use the websockets again to find the path with the AAANNNDD_SCENE socket. Saving the gid to a file, I wrote a pythons script to print out the pathways:

<img src="../images/FrostysSnowglobeScene.png"
	alt="Corridors"
	style="display: block; margin: 0 auto;
	width: 85%; height: auto"/>

<img src="../images/FrostysSnowglobeCorridorPath.png"
	alt="Corridor Path"
	style="display: block; margin: 0 auto"/>

Unfortunately, there doesn't seem to be a path to the rooms at the bottom, but we can get to two rooms at the top.  The first room takes us to a different challenge, and the room to the far right starts the maze to find Frosty.  The doors are marked with up arrows and the letters A and B. After passing through any door in the starting room, traveling through the doors a, b, right, left, right, left, down, down, up, up takes us through the maze.

<img src="../images/FrostysSnowglobeEnd.png"
	alt="Frosty's Snowglobe Machine"
	style="display: block; margin: 0 auto"/>

<h4 style="text-align: left;"><a href="SchrodingersScope.md" style="text-decoration: none; color: red"</a><< Schrödinger's Scope</h4><h4 style="text-align: right;"><a href="OnTheWire.md" style="text-decoration: none; color: green"</a>On the Wire >></h4>