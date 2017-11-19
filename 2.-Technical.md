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
A minimum amount of Combines will spawn on map start within the same points logic than [Citizen ones Spawning](#spawning). They will respawn after a fixed time when they get killed the same way as on map start.
##### In-Action
It will actively detect and chase the criminal with highest crime it is able to see, attacking him with a fire weapon when he is also using a fireable one (maybe only when having bullets to make more sense), and otherwise holding a stunstick representing the Combine is on the cuffing mode going to arrest him. When there is a high degree of action (fighting) going on between Combines and Citizens, best war music tracks from Half-Life 2 will play to excite everyone on the game. As soon as the Combine reaches a criminal and is able to arrest him, he will do so hitting him with the Stunstick (changing to this weapon first if it was not selected). Upon successfully cuffing a Citizen, he will be teleported instantly to the jails. When it does not have any visible criminal, it will walk randomly around.
##### Other
It should have an anti-stuck system too like Citizens do, otherwise it can be bad for not being able of chasing and attacking criminals. 

### Citizen Ration

### Ration Dispenser

## Internals related
### Standalone vs. HL2:DM implementations

| Feature  | Standalone | HL2MP |
| -------- | ------------------------ | ------------------- |
| Player vs. NPC death notices  | Extending player_death event functionality (parameters) to handle these cases | Workarounding player_death event using a fake bot with the name of last NPC involved in the death |
| Vehicle camera affecting other players | ~~Change the call "engine->SetAngles" or similar to an angle's function of the player~~ **UPDATE:** no implementaion difference, the one shown on right used instead (pending test) | Sending fake m_bEnterAnimOn (**+NEW**: m_bExitAnimOn -pending test-) from the corresponding network declaration |
| HUDs | Corresponding API | Corresponding hudmessage functions |
| Compatible anim models | Make .mdl anim overriding default path and which links to MP and SP extracted animations with also different paths | Server side CompatAnimModel features, which uses full character models with different paths than client-side defaults |

### External plugins compatibility
The mod aims to provide compatibility with external plugins where viable to carry out. This means ensuring actions triggered by both the mod and external plugins produce consistent results. Here are some featured/planned compatibilities necessary for correct logic behaviour:

#### Dialog priority rectifier
- Attempts to ensure that dialogs (e.g. menus) sent over the network from all sources are successfully displayed to the players (in Source, these dialogs have an associated level which will block incoming ones with lower level than the one that is currently displayed).

#### Player vars change detector
- Listens for changes happening on networked properties which are saved in database (e.g. health or ammo) in order to run the sync operations on the real-time sync processor.