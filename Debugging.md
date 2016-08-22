# Generic:

1. Add -nobreakpad (but never -nominidumps) to the SRCDS command-line options to enable the crash dumps.

# Windows:

2. Get Steam.dll and Steam2.dll from Steam installation (leave them in the Steam path or move them to the server directory).

When opening the dumps with Visual Studio they will attempt to load the source files from a compatible server.pdb file with it, whose directory must exist or be added on the Symbol Paths.

# Linux:

2. 