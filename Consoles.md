
### Consoles:

#### Purpose:
This documents the functionality in all consoles along with examples and with console they belong to.

#### Overview: ####
Core can have multiple consoles available.  Each console has different functionality depending on the type of console loaded.  The player will have a standard console, but a tester will have another console with elevated permissions.  Another console that is kind of on its own is the Lua console. ([Lua-Scripting|Lua Scripting])

#### Consoles: ####
* Standard: This is the standard console for players
* * show fps
* * show pos
* * hide fps
* * exit
* * exit all: for now both exit commands do the same thing
* * list: shows how to use all the commands
* * list plugins: lists all the loaded plugins
* * save console: saves the commands entered to a text file to ./ConsoleHistory.txt
* * load console: loads the commands from ./ConsoleHistory.txt
* * load console execute: loads the commands and executes them all in order
* * camera: shows the type of camera being used
* * team state PLAYER STATE: sets the character state of a player (only on the same team)
* * plugins: lists the plugins that are loaded
* Cheat: This is an admin tool used to modify the scene with more options
* * add player TYPE TEAM: adds a player
* * add obj TYPE: add a game object
* * list: add, obj, state, set, mission, scenario
* * set pos OBJ_NAME X Y Z: changes the position of a game object
* * set state PLAYER STATE: changes any player's state
* * mission start NAME: starts a mission
* * mission list available: lists the available missions
* * scenario load NAME: loads a scenario (assumes terrain is flat and Y = 0)
* * scenario list: lists the available scenarios 
* * players: list player names

#### Examples: ####

#### Piping: ####
The ogre console supports basic piping of commands.  When a command's output is longer then the console, it will display the output in chucks.  Each chuck will be listed as soon as the user presses any key, until the entire output is shown.  An example of this is the "list" command using multiple consoles (player and cheat console), the output will be more then the console size.

Every command can have its output piped to a file.  For example:

@@
list > file.txt
@@

This will take the "list" command's output and save it to the "file.txt" file.