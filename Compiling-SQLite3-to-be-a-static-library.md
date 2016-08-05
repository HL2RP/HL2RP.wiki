Linux:

gcc -c -m32 -fPIC sqlite3.c

gcc -shared -m32 -o libsqlite3.so -lpthread -fPIC sqlite3.o

"If your code is compiled with -fPIC, it's suitable for inclusion in a library - the library must be able to be relocated from its preferred location in memory to another address, there could be another already loaded library at the address your library prefers."

"Code that is built into shared libraries should normally be position-independent code, so that the shared library can readily be loaded at (more or less) any address in memory. The -fPIC option ensures that GCC produces such code."

Windows (VS2013 x86 Native Tools Command Prompt):

cl sqlite3.c

lib /out:sqlite3.lib sqlite3.obj

--------------------
(Dynamic dll loading not working at least on Windows, it crashes after asking for sqlite3.dll on startup):

cl sqlite3.c -DSQLITE_API=__declspec(dllexport) // creates dynamic .lib of reduced size

cl sqlite3.c -DSQLITE_API=__declspec(dllexport) -link -dll -out:sqlite3.dll