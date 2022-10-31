The dedicated server config file is found in Saved\Config\WindowsServer\ServerSettings.ini

This saved folder is by default found in %localappdata%\Icarus\ but can be changed using the -UserDir= command line.

<br/>

# ServerSettings.ini

## SessionName
Sets the session name in the server browser. 

**NOTE**: Currently not shown in server browser due to abuse concerns

<br/>

## JoinPassword
Password required to join the server. Leave empty to not use a password.

<br/>

## AdminPassword
Password required for using admin RCON commands.

**NOTE**: If left empty just using the RCON /AdminLogin will give admin privilege's to a player (effectively an empty password)

<br/>

## ResumeProspect **(true/false)**
If true, automatically resume the last prospect on startup.
True by default.

(See Prospect Setup and Load section for more info)

<br/>

## LastProspectName
The last prospect that was run on the server. Used by **ResumeProspect**.

<br/>

## LoadProspect
Prospect name to load on startup

(See Prospect Setup and Load section for more info)

<br/>

## CreateProspect
Create and launch a prospect on start up 

(See Prospect Setup and Load section for more info)

<br/>

## ShutdownIfNotJoinedFor _(seconds)_
When the server starts up, if no players join within this time, the server will shutdown and return to lobby. During this window the game will be paused.


Values of < 0 will cause the server to run indefinitely.


A value of 0 will cause the server to shutdown immediately.


Values of > 0 will wait that time in seconds.


Default value is 300 seconds (5 minutes).


**NOTE**: Only use low values if you want to use the lobby to start prospects each time.

<br/>

## ShutdownIfEmptyFor _(seconds)_
When the server becomes empty the server will shutdown and return to lobby after this time (in seconds). During this window the game will be paused.

Values of < 0 will cause the server to run indefinitely.

A value of 0 will cause the server to shutdown immediately.

Values of > 0 will wait that time in seconds.

Default value is 300 seconds (5 minutes).

<br/>
<br/>
<br/>

# Prospect Setup and Load
There are 3 main commands that can be used. These can be used from either command line, config file, or using the command window (RCON) when connecting to the server before it has loaded a prospect.

**NOTE**: If none of these commands are executed from command line or config on start up, the server will enter a waiting state that can be connected to. This allows executing RCON commands to start prospects as well as providing access to the UI flows for easier access.

These commands are (in the order that the server processes them on start up):

<br/>

## LoadProspect
Attempts to load a prospect by name from the Offline/Prospects/ folder.

<br/>

**Command line** -LoadProspect=[ProspectSaveName]

**Config** LoadProspect=[ProspectSaveName]

**RCON** LoadProspect [ProspectSaveName]
 
<br/>

## ResumeProspect
Resumes the last prospect from the config file (LastProspectName=[ProspectSaveName])

**NOTE**: By default the server will do this unless changing the config value to false

<br/>

**Command line** -ResumeProspect

**Config** ResumeProspect=True

**RCON** ResumeProspect

 <br/>

## CreateProspect
Creates and launches a new prospect.

<br/>

**Command line** -CreateProspect=”[ProspectType] [Difficulty] [Hardcore?] [SaveName]”

**Config** CreateProspect=[ProspectType] [Difficulty] [Hardcore?] [SaveName]

**RCON** CreateProspect [ProspectType] [Difficulty] [Hardcore?] [SaveName]

<br/>

_ProspectType_ - The internal name of the prospect to launch

_Difficulty_ - A value of 1 to 4 for the difficulty (1 = easy, 4 = extreme)

_Hardcore?_ - True or False value for if respawns are disabled

_SaveName_ - The save name to use for this prospect. Must be included for outposts, if not included with regular prospects this will generate a random name.

<br/>

**Example**: 
-CreateProspect="Tier1_Forest_Recon_0 3 false TestProspect01"
Will create a prospect on the tutorial prospect on hard difficulty and save it as TestProspect01

<br/>
<br/>
<br/>

# Command Line Args
 

## -UserDir=
Allows changing the base directory that Saved/ and other files are created in.

Path can be relative or absolute.

<br/>

## -saveddirsuffix=
Appends the Saved/ directory (where the logs/crash logs/saved player data/map data is stored) with the provided suffix.
E.g. -saveddirsuffix=player2   would use the folder Saved_player2/

<br/>

## -LOG=
Log path relative to the Saved/Logs/ folder

e.g. -Log=../MyLog.log to move the log up to the Saved folder and call it MyLog

<br/>

## -ABSLOG=
Absolute log path

May require elevated permissions depending on path

e.g. -ABS=C:\MyLog.log

<br/>

## -PORT=
Set the port to use

<br/>

## -MULTIHOME=
Sets the multi-home IP to use

<br/>

## -ResumeProspect
Automatically try to resume the last prospect on start up

(See Prospect Setup and Load section for more info)

<br/>

## -LoadProspect=[ProspectName]
Loads the prospect by name from Offline/Prospects/ on start up. 

(See Prospect Setup and Load section for more info)

<br/>

## -CreateProspect=”[ProspectType] [Difficulty] [Hardcore?] [SaveName]”
Creates and launches a prospect on start up using the passed in parameters.

(See Prospect Setup and Load section for more info)

<br/>
<br/>
<br/>

# Console/RCON Commands
RCON command, type / or \ then the command into the in game chat. 


E.g.   /AdminLogin password12345


NOTE: While not in a prospect you don’t need to include the slash before the command


<br/>
<br/>

**Dedicated Server Lobby Commands**

## LoadProspect _[ProspectName]_
Loads a prospect from the Offline/Prospects/ folder.
(See Prospect Setup and Load section for more info)

<br/>

## CreateProspect _[ProspectType] [Difficulty] [Hardcore] [SaveName]_
Starts a new prospect. 

_ProspectType_- the internal name for the prospect to run. 

_Difficulty_ - from 1 (easy) to 4 (extreme)

_Hardcore_ - True or False for if the prospect should allow respawning

_SaveName_ - The name of the file to save

(See Prospect Setup and Load section for more info)

<br/>

## ResumeProspect
Resumes the last run prospect or outpost.
(See Prospect Setup and Load section for more info)

<br/>
<br/>

**While in a prospect**

## AdminLogin _[Password]_
Gain admin privileges for the current player.

<br/>

## KickPlayer _[SteamId or PlayerName] [Reason (optional)]_ \*\*
Kick a player from the server using their steam id or player name. Player and still rejoin after this.

<br/>

## BanPlayer _[SteamId or PlayerName] [Reason (optional)]_ \*\*
Kick and ban a player from the server using their steam id or player name. Player will be added to saved ban list and will be blocked from successfully rejoining the server.

<br/>

## UnbanPlayer _[SteamId or PlayerName]_ \*\*
Removes a player from the ban list using their steam id or player name. This allows them to rejoin the server successfully.

<br/>

## ReturnToLobby \*\*
Kicks all players and returns the server to lobby.

<br/>

## ReturnToLobbyWhenEmpty \*\*
Sets the server to return to lobby as soon as the lobby becomes empty instead of using the configured _ShutdownIfEmptyFor_ value.

<br/> 

**\*\* Requires Admin privileges to use**