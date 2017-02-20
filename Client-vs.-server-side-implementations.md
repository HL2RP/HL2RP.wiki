| Feature  | Client side (Standalone) | Server side (HL2DM) |
| -------- | ------------------------ | ------------------- |
| Player vs. NPC death notices  | Extending player_death event functionality (parameters) to handle these cases | Workarounding player_death event using a fake bot with the name of last NPC involved in the death |
| Vehicle camera affecting other players | Change the call "engine->SetAngles" or similar to an angle's function of the player | Sending fake m_bEnterAnimOn from the corresponding network declaration |
| HUDs | Corresponding API | Corresponding hudmessage functions |