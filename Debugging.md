#On Windows

NEEDS Steam.dll AND Steam2.dll FROM STEAM PACKAGE INSTALLED FOR WORKING (CAN BE MOVED TO SERVER DIRECTORY INSTEAD)

Add -nobreakpad (but never -nominidumps) to the SRCDS command-line options to enable the crash dumps (*.mdmp files).
When opening these dumps with Visual Studio they will attempt to load the source files from the same paths as the SDK was compiled.