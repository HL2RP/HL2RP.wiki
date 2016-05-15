Fixed an often engine.dll crash (at binary level using a Hex Editor) being triggered by a supposed unnecessary condition on the source code. Uploaded on the Roleplay branch. (Pending test)

Instruction changes:


Original:

`FF 15 B0 C5 2E 10 (call ds:Error)`

Replaced:

`FF 15 B4 C5 2E 10 (call ds:Msg)`

Reference: https://github.com/LestaD/SourceEngine2007/blob/master/se2007/engine/sv_packedentities.cpp#L234