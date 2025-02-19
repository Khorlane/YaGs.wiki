# Welcome to the YaGs wiki!
## YaGs
Yet another Game server. YaGs is fairly simple [MUD](https://en.wikipedia.org/wiki/Multi-user_dungeon) server that is wholly contained in a single file `YaGs.c` of C code ([C11 Standard](https://en.wikipedia.org/wiki/C11_(C_standard_revision))).

# Developemnt Environment
The YaGs development environment is **Visual Studio 2022** running on Windows 11 with WSL2 Ubuntu-22.04.3-LTS. The Visual Studio project is configured to perform the 'build' process on WSL2 Ubuntu-22.04.3-LTS using WSL2 GCC Toolset. This means that YaGs.c _could_ be moved to a Linux machine and compiled.

## Sockets
YaGs, being a MUD server, uses [Berkeley sockets](https://en.wikipedia.org/wiki/Berkeley_sockets).
