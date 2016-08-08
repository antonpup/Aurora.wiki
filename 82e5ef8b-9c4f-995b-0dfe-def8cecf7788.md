# GameState_CSGO Class
 

A class representing various information retaining to Game State Integration of Counter-Strike: Global Offensive


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="ab53721e-1595-a81e-44e3-7199f43b367d">Aurora.Profiles.GameState</a><br />&nbsp;&nbsp;&nbsp;&nbsp;Aurora.Profiles.CSGO.GSI.GameState_CSGO<br />
**Namespace:**&nbsp;<a href="a13e9056-6b61-9134-af4e-529fdedbe574">Aurora.Profiles.CSGO.GSI</a><br />**Assembly:**&nbsp;Aurora (in Aurora.exe) Version: 1.0.0.0 (0.0.4.6)

## Syntax

**C#**<br />
``` C#
public class GameState_CSGO : GameState
```

**VB**<br />
``` VB
Public Class GameState_CSGO
	Inherits GameState
```

**C++**<br />
``` C++
public ref class GameState_CSGO : public GameState
```

**F#**<br />
``` F#
type GameState_CSGO =  
    class
        inherit GameState
    end
```

The GameState_CSGO type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="f05f38b7-76d0-2dfa-91c4-88236a04e945">GameState_CSGO()</a></td><td>
Creates a default GameState_CSGO instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="bbe50238-e48c-8e88-1ac4-592b4ffe8e88">GameState_CSGO(String)</a></td><td>
Creates a GameState_CSGO instance based on the passed json data.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="b7818475-d2f9-0e50-9308-2fbaeb6a245e">GameState_CSGO(GameState)</a></td><td>
A copy constructor, creates a GameState_CSGO instance based on the data from the passed GameState instance.</td></tr></table>&nbsp;
<a href="#gamestate_csgo-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="2e6edd68-2ba6-7915-f41f-9765712a85d1">Added</a></td><td>
A GameState with only added information</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="17ce1a71-fd91-23da-73e3-9bb87a1c01d0">AllPlayers</a></td><td>
Information about all players in the lobby</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="9023243f-aaf6-da82-7249-13807e500c06">Auth</a></td><td>
Information about GSI authentication</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="4a434c23-dc26-85f0-e20f-c5eb5158d97a">Map</a></td><td>
Information about the current map</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="923b9e82-4615-24ee-d701-da65c1034fff">Player</a></td><td>
Information about the current player</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="d8c8efd2-36bd-0a26-6022-4c90339e0905">Previously</a></td><td>
A previous GameState</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="12624153-ed8d-b8b0-00db-694c073e10e9">Provider</a></td><td>
Information about the provider of this GameState</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="49b11714-010e-24ed-cafb-b8b9775c903f">Round</a></td><td>
Information about the current round</td></tr></table>&nbsp;
<a href="#gamestate_csgo-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="6abf6df1-8c39-d549-e082-386aaf7c171f">ToString</a></td><td>
Displays the JSON, representative of the GameState data
 (Inherited from <a href="ab53721e-1595-a81e-44e3-7199f43b367d">GameState</a>.)</td></tr></table>&nbsp;
<a href="#gamestate_csgo-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="2a352271-f650-7492-e050-68d82ee6240b">_ParsedData</a></td><td> (Inherited from <a href="ab53721e-1595-a81e-44e3-7199f43b367d">GameState</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="1160313c-5782-6952-fdb8-e75c698e3b5d">json</a></td><td> (Inherited from <a href="ab53721e-1595-a81e-44e3-7199f43b367d">GameState</a>.)</td></tr></table>&nbsp;
<a href="#gamestate_csgo-class">Back to Top</a>

## See Also


#### Reference
<a href="a13e9056-6b61-9134-af4e-529fdedbe574">Aurora.Profiles.CSGO.GSI Namespace</a><br />