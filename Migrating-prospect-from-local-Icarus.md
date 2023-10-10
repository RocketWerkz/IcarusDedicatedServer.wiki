# MAKE A BACKUP OF YOUR PROSPECT FILE

Changing the File Name, or the json data of your ProspectName.json, will corrupt your saved data. 
The corrupt data will save into the prospect and become UNRECOVERABLE

# LOCATE PROSPECT FILE

Locate your prospect file from your local session of play.

`%UserProfile%\AppData\Local\Icarus\Saved\PlayerData\ {yourSteamIDNumber} \Prospects\ {ProspectName.json}`

# SETUP DESTINATION FOLDERS

Browse Local Files from Steam again, go to folder: `\steamapps\common\Icarus Dedicated Server\Icarus\Saved`

Create a new folder PlayerData

Now in PlayerData, create a new folder DedicatedServer

Now in DedicatedServer, create a new folder Prospects 

Resulting structure: `\steamapps\common\Icarus Dedicated Server\Icarus\Saved\PlayerData\DedicatedServer\Prospects`

# COPY PROSPECT FILE

Copy from:      `%UserProfile%\AppData\Local\Icarus\Saved\PlayerData\ {yourSteamIDNumber}\Prospects\ {ProspectName.json}`

Paste it in:    `\steamapps\common\Icarus Dedicated Server\Icarus\Saved\PlayerData\DedicatedServer\Prospects\`

Resulting in:   `\steamapps\common\Icarus Dedicated Server\Icarus\Saved\PlayerData\DedicatedServer\Prospects\{YourUneditedProspect.json}`

