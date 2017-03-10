Proven GetSteamID(CSteamID *pID) can't be used for networkidstring validation!!
Use my overriden function CBasePlayer::GetNetworkIDString() instead (checking strlen > 0)