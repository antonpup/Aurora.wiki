# PlayerNode Class
 

Information about a player


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_Aurora_Profiles_Node">Aurora.Profiles.Node</a><br />&nbsp;&nbsp;&nbsp;&nbsp;Aurora.Profiles.Payday_2.GSI.Nodes.PlayerNode<br />
**Namespace:**&nbsp;<a href="N_Aurora_Profiles_Payday_2_GSI_Nodes">Aurora.Profiles.Payday_2.GSI.Nodes</a><br />**Assembly:**&nbsp;Aurora (in Aurora.exe) Version: 1.0.0.0 (0.0.4.6)

## Syntax

**C#**<br />
``` C#
public class PlayerNode : Node
```

The PlayerNode type exposes the following members.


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
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#playernode-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_Aurora_Profiles_Node__ParsedData">_ParsedData</a></td><td> (Inherited from <a href="T_Aurora_Profiles_Node">Node</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Aurora_Profiles_Payday_2_GSI_Nodes_PlayerNode_Armor">Armor</a></td><td>
Player armor information</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Aurora_Profiles_Payday_2_GSI_Nodes_PlayerNode_Character">Character</a></td><td>
Player character</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Aurora_Profiles_Payday_2_GSI_Nodes_PlayerNode_DownTime">DownTime</a></td><td>
The time left on downed timer</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Aurora_Profiles_Payday_2_GSI_Nodes_PlayerNode_FlashAmount">FlashAmount</a></td><td>
The flashed amount [0.0f - 1.0f]</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Aurora_Profiles_Payday_2_GSI_Nodes_PlayerNode_Health">Health</a></td><td>
Player health information</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Aurora_Profiles_Payday_2_GSI_Nodes_PlayerNode_IsLocalPlayer">IsLocalPlayer</a></td><td>
A boolean representing if this is the local player</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Aurora_Profiles_Payday_2_GSI_Nodes_PlayerNode_IsSwanSong">IsSwanSong</a></td><td>
A boolean representing if this player is in swan song</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Aurora_Profiles_Payday_2_GSI_Nodes_PlayerNode_Level">Level</a></td><td>
Player level</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Aurora_Profiles_Payday_2_GSI_Nodes_PlayerNode_Name">Name</a></td><td>
Player name</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Aurora_Profiles_Payday_2_GSI_Nodes_PlayerNode_Rank">Rank</a></td><td>
Player infamy rank</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Aurora_Profiles_Payday_2_GSI_Nodes_PlayerNode_State">State</a></td><td>
Player state</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Aurora_Profiles_Payday_2_GSI_Nodes_PlayerNode_SuspicionAmount">SuspicionAmount</a></td><td>
The suspicion amount [0.0f - 1.0f]</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_Aurora_Profiles_Payday_2_GSI_Nodes_PlayerNode_Weapons">Weapons</a></td><td>
Player weapons information</td></tr></table>&nbsp;
<a href="#playernode-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Aurora_Profiles_Payday_2_GSI_Nodes">Aurora.Profiles.Payday_2.GSI.Nodes Namespace</a><br />