## Mod playing related
### Citizen
#### Controlled by A.I.
On the best conditions, he randomly walks around freely. If his role is being a Vendor or other sort of "static" city worker, then he will stay near his job position but being able to walk still. When he is attacked or robbed by player Citizens, he will fight back if having a weapon (not all should have weapons). The rule of staying near his work position still applies even when shooting attackers. He should respawn when getting killed after a fixed amount of time at his initial saved position.

### Combine
#### Controlled by player
##### Spawning
It spawns on map start with more priority at the saved map points added by administrators and at the map internal ones preferably in a circular way until reaching that amount. Map spawns are used in following left to right priority: info_player_combine, info_player_start, info_player_deathmatch, info_player_rebel.
##### In-Action
Upon successfully cuffing a Citizen, he will not be able to do any physical interaction but instead switch to an humilliation pose if available on his model (for example laying on ground or standing still but with a scared gesture). At that time he will also become parented (with collisions disabled) to the Combine who cuffed him, who must then take him to the jails. If that Combine gets killed during this process then the Citizen will be able to act normally again (being a criminal still). Once a Combine player successfully puts him on jails (maybe checking that automatically), he will be able to move but not to use items or attack.
#### Controlled by A.I.
##### Spawning
A minimum amount of Combines will spawn on map start within the same points logic than [Player ones Spawning](#spawning). They will respawn after a fixed time when they get killed the same way as on map start.
##### In-Action
It will actively detect and chase the criminal with highest crime it is able to see, attacking him with a fire weapon when he is also using a fireable one (maybe only when having bullets to make more sense), and otherwise holding a stunstick representing the Combine is on the cuffing mode going to arrest him. When there is a high degree of action (fighting) going on between Combines and Citizens, best war music tracks from Half-Life 2 will play to excite everyone on the game. As soon as Combine reaches a criminal and is able to arrest him, he will do so with hitting him the Stunstick (changing to this weapon first if it was not selected). Upon successfully cuffing a Citizen, he will be teleported instantly to the jails. When it does not have any visible criminal, it will walk randomly around.
##### Other
It should have an anti-stuck system too like Citizens do, otherwise it can be bad for not being able of chasing and attacking criminals. 

### Citizen Ration

### Ration Dispenser

## Internals related
### DB interaction regarding benefits
- If some benefits with more than a single unit as maximum (e.g. ammo), aren't loaded yet from database, and that amount changes, an "insert or update" operation is sent to the database in an additive manner, since otherwise trying to set the new amount would override the amount that maybe was already stored, which would be senseless. Benefits with a single unit as maximum (such as a player weapon) are not affected by these thoughts.
- If benefits with a single unit as maximum (the weapon example again) aren't loaded yet from database, and they are removed, they don't get dropped from database.
- When benefits are retrieved from database, they are added up to the player instead of overrided with the database amounts (ammo example). Otherwise it would senseless and cause instant player disappointment. Same principle as the mentioned database updating logic.

### Standalone vs. HL2:DM implementations

| Feature  | Standalone | HL2MP |
| -------- | ------------------------ | ------------------- |
| Player vs. NPC death notices  | Extending player_death event functionality (parameters) to handle these cases | Workarounding player_death event using a fake bot with the name of last NPC involved in the death |
| Vehicle camera affecting other players | ~~Change the call "engine->SetAngles" or similar to an angle's function of the player~~ **UPDATE:** no implementaion difference, the one show on right used instead (pending test) | Sending fake m_bEnterAnimOn (**+NEW**: m_bExitAnimOn -pending test-) from the corresponding network declaration |
| HUDs | Corresponding API | Corresponding hudmessage functions |
| Compatible anim models | Make .mdl anim overriding default path and which links to MP and SP extracted animations with also different paths | Server side CompatAnimModel features, which uses full character models with different paths than client-side defaults |

### External plugins compatibility
The mod aims to provide a generic, no vendor specific, compatibility with external plugins where viable to carry out. This means ensuring that same kinds of actions triggered by the mod and external plugins produce equally safe outputs. Here are some featured/planned compatibilities that can cause undesired results otherwise:

- Dialog priority rectifier: networked dialogs in Source, such as menus, have an associated priority level. When a dialog is being displayed to the player, only new dialogs with higher priority can override the existing and be shown to the player. This rectifier component hooks into the code that is executed when a new dialog is about to be sent to a player (from any source -either mod or external-), in order to fix the incoming dialog's priority level with the maximum one between it and the priority from the last one sent, again by any source (this data is remembered by the mod at each server-side player representation, and updated when necessary). All this process will effectively display the incoming dialog to that player. Note that this won't succeed with players that connect having a dialog with enough priority, until they close it, it gets closed automatically after the related dialog time (Source allows max. 200 seconds), or eventually has a less priority than an incoming dialog.

- HL2 player properties changes detector: this feature is related with database syncing. Certain common player goods such as ammo/weapons can be updated from external plugins by either triggering or not few functions on the mod (pieces of code), that in place the mod always triggers when doing those updates. While relaying on these functions would be the natural, clean and more efficient way to update those changes on the database, if it behaved like that (putting now the ammo changes as an example), then inconsistent, fake ammo amounts would be stored on database and load different ammo when player joined later on the server (the database updating is ment to be done in real time instead of being triggered on occasional events such as disconnecting, as done more typically by plugins). This compatibility component detects those property changes directly in order to trigger database update operations with live updated data.