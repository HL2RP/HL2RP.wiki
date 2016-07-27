#On Windows

NEEDS Steam.dll AND Steam2.dll FROM STEAM PACKAGE INSTALLED FOR WORKING (CAN BE MOVED TO SERVER DIRECTORY INSTEAD)

Add -nobreakpad (but never -nominidumps) to the SRCDS command-line options to enable the crash dumps (*.mdmp files).
When opening these dumps with Visual Studio they will attempt to load the source files from the same dll path. If dll path differs the symbol settings can be used to search it, and it should have equal to the one at the crashed server.