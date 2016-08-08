# GameState_Dota2 Class
 

A class representing various information retaining to Game State Integration of Dota 2


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_Aurora_Profiles_GameState">Aurora.Profiles.GameState</a><br />&nbsp;&nbsp;&nbsp;&nbsp;Aurora.Profiles.Dota_2.GSI.GameState_Dota2<br />
**Namespace:**&nbsp;<a href="N_Aurora_Profiles_Dota_2_GSI">Aurora.Profiles.Dota_2.GSI</a><br />**Assembly:**&nbsp;Aurora (in Aurora.exe) Version: 1.0.0.0 (0.0.4.6)

## Syntax

**C#**<br />
``` C#
public class GameState_Dota2 : GameState
```

The GameState_Dota2 type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_Profiles_Dota_2_GSI_GameState_Dota2__ctor">GameState_Dota2()</a></td><td>
Creates a default GameState_Dota2 instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_Profiles_Dota_2_GSI_GameState_Dota2__ctor_2">GameState_Dota2(String)</a></td><td>
Creates a GameState instance based on the passed json data.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_Profiles_Dota_2_GSI_GameState_Dota2__ctor_1">GameState_Dota2(GameState)</a></td><td>
A copy constructor, creates a GameState_Dota2 instance based on the data from the passed GameState instance.</td></tr></table>&nbsp;
<a href="#gamestate_dota2-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aurora_Profiles_Dota_2_GSI_GameState_Dota2_Abilities">Abilities</a></td><td>
Information about the local player's hero abilities</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aurora_Profiles_Dota_2_GSI_GameState_Dota2_Auth">Auth</a></td><td>
Information about GSI authentication</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aurora_Profiles_Dota_2_GSI_GameState_Dota2_Hero">Hero</a></td><td>
Information about the local player's hero</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aurora_Profiles_Dota_2_GSI_GameState_Dota2_Items">Items</a></td><td>
Information about the local player's hero items</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aurora_Profiles_Dota_2_GSI_GameState_Dota2_Map">Map</a></td><td>
Information about the current map</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aurora_Profiles_Dota_2_GSI_GameState_Dota2_Player">Player</a></td><td>
Information about the local player</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aurora_Profiles_Dota_2_GSI_GameState_Dota2_Previously">Previously</a></td><td>
A previous GameState</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Aurora_Profiles_Dota_2_GSI_GameState_Dota2_Provider">Provider</a></td><td>
Information about the provider of this GameState</td></tr></table>&nbsp;
<a href="#gamestate_dota2-class">Back to Top</a>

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
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_Profiles_GameState_ToString">ToString</a></td><td>
Displays the JSON, representative of the GameState data
 (Inherited from <a href="T_Aurora_Profiles_GameState">GameState</a>.)</td></tr></table>&nbsp;
<a href="#gamestate_dota2-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_Aurora_Profiles_GameState__ParsedData">_ParsedData</a></td><td> (Inherited from <a href="T_Aurora_Profiles_GameState">GameState</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_Aurora_Profiles_GameState_json">json</a></td><td> (Inherited from <a href="T_Aurora_Profiles_GameState">GameState</a>.)</td></tr></table>&nbsp;
<a href="#gamestate_dota2-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Aurora_Profiles_Dota_2_GSI">Aurora.Profiles.Dota_2.GSI Namespace</a><br />