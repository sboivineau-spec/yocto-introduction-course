# Toolchain used:

aarch64--glibc--stable-2026.08-1 from bootlin

# build command

make clean && make all

# runtime loader choice

by default, the local path is used in Makefile with -Wl,-rpath,'$$ORIGIN' to indicate where look for the library, but it's possible to move the libmessage.so to ./newdir and modify the Makefile with -Wl,-rpath,'$$ORIGIN/newdir'
Then the output of readelf -d hello will be
 0x000000000000001d (RUNPATH)            Bibliothèque runpath :[$ORIGIN/newdir]
and the libmessage.so will be looked for in newdir

# problems solved

The warning of compilation due to unused arguments was removed with (void)(argc);


