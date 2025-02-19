# Welcome to the YaGs wiki!
## YaGs
Yet another Game server. YaGs is fairly simple [MUD](https://en.wikipedia.org/wiki/Multi-user_dungeon) server that is in a single file `YaGs.c` of C code ([C11 Standard](https://en.wikipedia.org/wiki/C11_(C_standard_revision))).

## Wiki
The content of this wiki **DOES NOT** attempt to provide understanding of the following topics:
* The C programming language
* Visual Studio 2022
* Socket programming
* OS environments and tools (Windows, Linux, WSL, GCC)
* MUDs and MUD terminology

The content of this wiki **DOES** attempt to provide an understanding of the major blocks of code within `YaGs.c` and the supporting directories and files that are required to make YaGs a functional MUD.

# Development
## Environment
The YaGs development environment is **Visual Studio 2022** running on Windows 11 with WSL2 Ubuntu-22.04.3-LTS installed. The Visual Studio project is configured to perform the 'build' process on WSL2 Ubuntu-22.04.3-LTS using WSL2 GCC Toolset. This means that `YaGs.c` _could_ be moved to a Linux machine and compiled without making any changes.

## Sockets
YaGs, being a MUD server, uses [Berkeley sockets](https://en.wikipedia.org/wiki/Berkeley_sockets) on operates in [non-blocking](https://en.wikipedia.org/wiki/Berkeley_sockets#Blocking_and_non-blocking_mode) mode. 

## Strings
There are a few custom string functions to do things like [trim](https://en.wikipedia.org/wiki/Trimming_(computer_programming)).

## Files
All files are simple ASCII [text files](https://en.wikipedia.org/wiki/Text_file) with one exception, the player data is stored in a [binary file](https://en.wikipedia.org/wiki/Binary_file).

# License
YaGs is licensed under the [Unlicense](https://unlicense.org/). You are free to use any of the YaGs code without any restrictions.