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

### DB interaction regarding goods
- If some benefits aren't loaded yet, and more of them are given, send an additive query to the database with the new obtained goods amount.
- If some benefits aren't loaded yet, and part of them is removed, don't decrease the amount on DB, because stored benefits are always additive on loading too.
- When benefits are loaded, increase them on the player instead of overriding the DB amount (same additive principle)

### Standalone vs. HL2:DM implementations

| Feature  | Standalone | HL2MP |
| -------- | ------------------------ | ------------------- |
| Player vs. NPC death notices  | Extending player_death event functionality (parameters) to handle these cases | Workarounding player_death event using a fake bot with the name of last NPC involved in the death |
| Vehicle camera affecting other players | Change the call "engine->SetAngles" or similar to an angle's function of the player | Sending fake m_bEnterAnimOn from the corresponding network declaration |
| HUDs | Corresponding API | Corresponding hudmessage functions |
| Compatible anim models | Make .mdl anim overriding default path and which links to MP and SP extracted animations with also different paths | Server side CompatAnimModel features, which uses full character models with different paths than client-side defaults |

### Database Manager basic diagram (Fast DAL - fastdal.cpp)

![RP Fast DAL model](https://lh6.googleusercontent.com/2cRohw3ITXsd95-iVv42qLwrmyjvnkiG0XcpHzd8nByovITF--WqYzpZbxVArTshXRC57v8ryTeJMBI=w1600-h750)