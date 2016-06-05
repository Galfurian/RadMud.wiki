# Compiling
------------
This page provides all the information in order to compile the Mud.

## Libraries
------------
In order to compile the mud the following libraries need to be installed:
 * **pthread** (For npc non-blocking behaviour).
 * **sqlite3** (For offline data storage).
 * **lua** (For npc behaviour).
 * **zlib** (For compressed communication).

## Compiling - Unix
------------
The standard procedure:
 1. Create a build directory, it helps you keep everything cleaner
 2. Move into it.
 3. Execute the cmake command and provide the parent directory.
 4. [Option] I've provided two supplementary options: **USE_CLANG**, **FLAG_EVERYTHING**.
 5. Execute make.

Therefore, the commands are:
```
mkdir build
cd build
cmake ..
ccmake .
make
```

## Compiling - Windows
------------
I'm developing the mud both on Unix and Windows machines. Under windows I'm using cygwin. All the libraries which the mud requires are provided by cygwin. **The procedure is the same.**

## Execution
------------
After compiling the mud, just execute the bin
```
./RadMud
```

----
Back to [Home](https://github.com/Galfurian/RadMud/wiki/Home).