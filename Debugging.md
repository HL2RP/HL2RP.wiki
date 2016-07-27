#On Windows

NEEDS Steam/Steam.dll AND Steam/Steam2.dll INSTALLED FOR WORKING

Add -nobreakpad (but never -nominidumps) to the SRCDS command-line options to enable the crash dumps (*.mdmp files).
When opening these dumps with Visual Studio they will attempt to load the source files from the same paths as the SDK was compiled.