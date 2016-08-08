<table>
<tbody>
<tr>
<td><a href="#gamestate_csgo">GameState_CSGO</a></td>
<td><a href="#allplayersnode">AllPlayersNode</a></td>
</tr>
<tr>
<td><a href="#authnode">AuthNode</a></td>
<td><a href="#bombstate">BombState</a></td>
</tr>
<tr>
<td><a href="#mapnode">MapNode</a></td>
<td><a href="#mapphase">MapPhase</a></td>
</tr>
<tr>
<td><a href="#mapteamnode">MapTeamNode</a></td>
<td><a href="#matchstatsnode">MatchStatsNode</a></td>
</tr>
<tr>
<td><a href="#playeractivity">PlayerActivity</a></td>
<td><a href="#playernode">PlayerNode</a></td>
</tr>
<tr>
<td><a href="#playerstatenode">PlayerStateNode</a></td>
<td><a href="#playerteam">PlayerTeam</a></td>
</tr>
<tr>
<td><a href="#providernode">ProviderNode</a></td>
<td><a href="#roundnode">RoundNode</a></td>
</tr>
<tr>
<td><a href="#roundphase">RoundPhase</a></td>
<td><a href="#roundwinteam">RoundWinTeam</a></td>
</tr>
<tr>
<td><a href="#weaponnode">WeaponNode</a></td>
<td><a href="#weaponsnode">WeaponsNode</a></td>
</tr>
<tr>
<td><a href="#weaponstate">WeaponState</a></td>
<td><a href="#weapontype">WeaponType</a></td>
</tr>
</tbody>
</table>


## GameState_CSGO

A class representing various information retaining to Game State Integration of Counter-Strike: Global Offensive

### Constructor

Creates a default GameState_CSGO instance.

### Constructor(other_state)

A copy constructor, creates a GameState_CSGO instance based on the data from the passed GameState instance.

| Name | Description |
| ---- | ----------- |
| other_state | *Aurora.Profiles.GameState*<br>The passed GameState |

### Constructor(JSONstring)

Creates a GameState_CSGO instance based on the passed json data.

| Name | Description |
| ---- | ----------- |
| JSONstring | *System.String*<br>The passed json data |

### Added

A GameState with only added information

### AllPlayers

Information about all players in the lobby

### Auth

Information about GSI authentication

### Map

Information about the current map

### Player

Information about the current player

### Previously

A previous GameState

### Provider

Information about the provider of this GameState

### Round

Information about the current round


## AllPlayersNode

A class representing player information for all players

### Count

The number of players

### GetByName(Name)

Retrieves a PlayerNode from all players based on player's name

| Name | Description |
| ---- | ----------- |
| Name | *System.String*<br>The name of the player to find |

#### Returns

A PlayerNode pertaining to the specified player

### GetBySteamID(SteamID)

Retrieves a PlayerNode from all players based on player's steam ID

| Name | Description |
| ---- | ----------- |
| SteamID | *System.String*<br>The steam ID of a player to find |

#### Returns

A PlayerNode pertaining to the specified player

### GetEnumerator

Retrieves the enumerator for all players list

#### Returns

The enumerator

### GetTeam(Team)

Retrieves a list of players who are on a specified team

| Name | Description |
| ---- | ----------- |
| Team | *Aurora.Profiles.CSGO.GSI.Nodes.PlayerTeam*<br>The team to lookup |

#### Returns

A list of players

### Item(System.Int32)

Gets the player at a specified index

| Name | Description |
| ---- | ----------- |
| index | *Unknown type*<br>The index |

#### Returns

A PlayerNode pertaining to the specified index


## AuthNode

A class representing the authentication information for GSI

### Token

The auth token sent by GSI


## BombState

Enum list for each bomb state

### Defused

Bomb defused state

### Exploded

Bomb exploded state

### Planted

Bomb plated state

### Undefined

Undefined state

### Aurora.Profiles.CSGO.GSI.Nodes.MapMode.Casual

Casual gamemode

### Aurora.Profiles.CSGO.GSI.Nodes.MapMode.Competitive

Competitive gamemode

### Aurora.Profiles.CSGO.GSI.Nodes.MapMode.CoopMission

Cooperational mission gamemode

### Aurora.Profiles.CSGO.GSI.Nodes.MapMode.Custom

Custom gamemode

### Aurora.Profiles.CSGO.GSI.Nodes.MapMode.DeathMatch

Deathmatch gamemode

### Aurora.Profiles.CSGO.GSI.Nodes.MapMode.GunGameProgressive

Gun Game

### Aurora.Profiles.CSGO.GSI.Nodes.MapMode.GunGameTRBomb

Arms Race/Demolition gamemode

### Aurora.Profiles.CSGO.GSI.Nodes.MapMode.Undefined

Undefined gamemode


## MapNode

Class representing information about the map

### Mode

Current gamemode

### Name

Name of the current map

### Phase

Current phase of the map

### Round

Current round

### TeamCT

Counter-Terrorist team information

### TeamT

Terrorist team information


## MapPhase

Enum list for each phase of the map

### GameOver

Match Over phase

### Intermission

Intermission phase

### Live

Live match phase

### Undefined

Undefined phase

### Warmup

Warmup phase


## MapTeamNode

Class representing team information

### Score

Team score


## MatchStatsNode

Class representing various player statistics

### Assists

Amount of assists

### Deaths

Amount of deaths

### Kills

Amount of kills

### MVPs

Amount of MVPs

### Score

The score


## PlayerActivity

Enum for various player activities

### Menu

In a menu

### Playing

In a game

### TextInput

In a console/chat

### Undefined

Undefined


## PlayerNode

Class representing player information

### Activity

Player's current activity state

### Clan

Player's clan tag

### MatchStats

Player's match statistics

### Name

Player's name

### State

Player's state information

### SteamID

Player's steam ID

### Team

Player's team

### Weapons

Player's current weapons


## PlayerStateNode

Class representing various player states

### Armor

Player's armor

### Burning

Player's burning amount

### Flashed

Player's flash amount

### Health

Player's health

### Helmet

Boolean representing whether or not the player has a helmet

### Money

Player's current money

### RoundKillHS

Player's current round kills (headshots only)

### RoundKills

Player's current round kills

### Smoked

Player's smoked amount


## PlayerTeam

Enum for each team

### CT

Counter-Terrorist team

### T

Terrorist team

### Undefined

Undefined


## ProviderNode

Information about the provider of this GameState

### AppID

Game's Steam AppID

### Name

Game name

### SteamID

Local player's Steam ID

### TimeStamp

Current timestamp

### Version

Game's version


## RoundNode

Class representing information about the round

### Bomb

Current bomb state

### Phase

Current round phase

### WinTeam

Round winning team


## RoundPhase

Enum list for each round phase

### FreezeTime

Round paused phase

### Live

Live round phase

### Over

Round over phase

### Undefined

Undefined phase


## RoundWinTeam

Enum lust for each winning team

### CT

Counter-Terrorist team

### T

Terrorist team

### Undefined

Undefined team


## WeaponNode

A class representing weapon information

### AmmoClip

Curren amount of ammo in the clip

### AmmoClipMax

The maximum amount of ammo in the clip

### AmmoReserve

The amount of ammo in reserve

### Name

Weapon's name

### Paintkit

Weapon's skin name

### State

Weapon's state

### Type

Weapon type


## WeaponsNode

Class representing information about player's weapons

### ActiveWeapon

Player's currently active weapon

### Count

The number of weapons a player has in their inventory

### Item(System.Int32)

Gets the weapon at a specific index

| Name | Description |
| ---- | ----------- |
| index | *Unknown type*<br>The index to retrieve a weapon at |

#### Returns

A weapon node at the specified index


## WeaponState

Enum list for all weapon states

### Active

Active (in hand)

### Holstered

Holstered

### Reloading

Reloading

### Undefined

Undefined


## WeaponType

Enum list for all types of weapons

### C4

C4

### Grenade

Grenade

### Knife

Knife

### MachineGun

Machine gun

### Pistol

Pistol

### Rifle

Rifle

### Shotgun

Shotgun

### SniperRifle

Sniper rifles

### StackableItem

Stackable Item

### SubmachineGun

Submachine gun

### Undefined

Undefined
