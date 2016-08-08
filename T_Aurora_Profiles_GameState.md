# GameState Class
 

A class representing various information retaining to the game.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Aurora.Profiles.GameState<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Aurora_Profiles_CSGO_GSI_GameState_CSGO">Aurora.Profiles.CSGO.GSI.GameState_CSGO</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Aurora_Profiles_Dota_2_GSI_GameState_Dota2">Aurora.Profiles.Dota_2.GSI.GameState_Dota2</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Aurora_Profiles_GameState_Wrapper">Aurora.Profiles.GameState_Wrapper</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Aurora_Profiles_Payday_2_GSI_GameState_PD2">Aurora.Profiles.Payday_2.GSI.GameState_PD2</a><br />
**Namespace:**&nbsp;<a href="N_Aurora_Profiles">Aurora.Profiles</a><br />**Assembly:**&nbsp;Aurora (in Aurora.exe) Version: 1.0.0.0 (0.0.4.6)

## Syntax

**C#**<br />
``` C#
public class GameState
```

The GameState type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_Profiles_GameState__ctor">GameState()</a></td><td>
Creates a default GameState instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_Profiles_GameState__ctor_2">GameState(String)</a></td><td>
Creates a GameState instance based on the passed json data.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Aurora_Profiles_GameState__ctor_1">GameState(GameState)</a></td><td>
A copy constructor, creates a GameState instance based on the data from the passed GameState instance.</td></tr></table>&nbsp;
<a href="#gamestate-class">Back to Top</a>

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
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#gamestate-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_Aurora_Profiles_GameState__ParsedData">_ParsedData</a></td><td /></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_Aurora_Profiles_GameState_json">json</a></td><td /></tr></table>&nbsp;
<a href="#gamestate-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Aurora_Profiles">Aurora.Profiles Namespace</a><br />