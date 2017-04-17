### Citizen

### Combine
#### Spawning
A minimum amount of Combines will spawn on map start with more priority at the saved Combine map points added by administrators and at the map internal ones preferably in a circular way until reaching that amount. Map spawns are used in following left to right priority: info_player_combine, info_player_start, info_player_deathmatch, info_player_rebel. The Combines respawn after a fixed time when they get killed the same way as on map start.
#### In-Action
It will actively detect and chase the criminal with highest crime it is able to see, attacking him with a fire weapon when he is also using a fireable one (maybe only when having bullets to make more sense), and otherwise holding a stunstick representing the Combine is on the cuffing mode going to arrest him. When there is a high degree of action (fighting) going on between Combines and Citizens, best war music tracks from Half-Life 2 will play to excite everyone on the game.
#### Other
They should have an anti-stuck system too like Citizens do, otherwise it can be bad for not being able of chasing and attacking criminals. 

### Citizen Ration

### Ration Dispenser
They must add only a small amount of crime to criminal Citizens who attempt to use it.

### Standalone vs. HL2:DM implementations

| Feature  | Standalone | HL2MP |
| -------- | ------------------------ | ------------------- |
| Player vs. NPC death notices  | Extending player_death event functionality (parameters) to handle these cases | Workarounding player_death event using a fake bot with the name of last NPC involved in the death |
| Vehicle camera affecting other players | Change the call "engine->SetAngles" or similar to an angle's function of the player | Sending fake m_bEnterAnimOn from the corresponding network declaration |
| HUDs | Corresponding API | Corresponding hudmessage functions |
| Compatible anim models | Make .mdl anim overriding default path and which links to MP and SP extracted animations with also different paths | Server side CompatAnimModel features, which uses full character models with different paths than client-side defaults |