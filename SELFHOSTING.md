# GUIDE FOR SELFHOSTING

## Windows

### REQUIREMENTS
- a Visual Studio 2019 or later installation + CPP desktop dev modules
- DPP Version 9.0.16
- CURL to be installed on your machine
- spdlog (x64)
- git (if not using VS' tools)

### INSTRUCTIONS

1. clone source using `git clone https://github.com/Progame03/Beerist-Bot.git` **or** use VS' integrated git tools
2. open the project file (.sln) in visual studio
3. make sure to link **DPP Version 9.0.16**(will get updated ASAP) correctly (guide for it is [here](https://dpp.dev/build-a-discord-bot-windows-visual-studio.html))
4. hit `F5` or ctr+shift+B (depends on localization)
5. add all required parameters to `baseconfig.json`
6. start up the bot using the local windows debugger or fire up the executable directly
7. congrats, you've now compiled your very own build of the Beerist which can be hosted on any Machine!


## Linux

### REQUIREMENTS

- GCC installation that supports C++ 17
- DPP Version 9.0.16 (global installation)
- CMake 3.22
- CURL to be installed on your machine
- git
- spdlog (x64)