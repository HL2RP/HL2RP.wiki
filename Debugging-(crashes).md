# Debugging crashes guide:

1. Add -nobreakpad (but never -nominidumps) to the SRCDS command-line options to enable the crash dumps.

2. Get Steam.dll and Steam2.dll (on Windows) or ?.so and ?.so (on Linux) from Steam installation (leave them in the Steam path or move them to the server directory).

3. When server crashes, it will create a .mdmp (on Windows) crash dump on the root directory.

4. On Windows: open the crash dump with Visual Studio and click Debug (with Native only). It will attempt to load the source code from a compatible server.pdb file with server.dll, whose directory must exist or be added on the Symbol Paths.