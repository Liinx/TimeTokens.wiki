## Useful Information:
The plugin has one main command that is used in combination with the sub command to get the wanted result, Main command is called
**`timetokens`** and it has additional aliases **`timetoken`**, **`tt`**, **`token`**, **`tokens`** that you can use instead.  
All arguments that that are inside **`<>`** are required while the arguments inside **`[]`** are optional.  
***

## List of commands:

* **`/TT CheckTime <PlayerName> [ServerName]`** - Used to check how much time a player has spend on the network or specific server.​  
* **`/TT CheckToken <PlayerName> [ServerName]`** - Used to check how many tokens a player has or to check how much they earned on a specific server.​  
* **`/TT TopTime [Page]`** - Show a list of players with the most time spend on the server, if you do not specify the page you will get list of top 10.​  
* **`/TT GiveToken <PlayerName> <Amount>`** - Used to add a certain amount of tokens to players already existing amount.​  
* **`/TT SetToken <PlayerName> <Amount>`** - Used to set exact amount tokens to a player.​  
* **`/TT TakeTokens <PlayerName> <Amount>`** - Used to remove certain amount of tokens from a player, if the player has less then specified amount tokens wont be removed.​  
* **`/TT Execute <PlayerName> <Amount> <CommandMapping>`** - This command will check if the player has amount of tokens specified, if he does it will executed command from the config file linked to the command mapping on to the targeted player. You can use this command in combination with custom GUI menus that you create in config file to create a nice looking token shops for players to spend there tokens and buy all the cool reward you chose.​  
* **`/TT Menu [MenuName]`** - This command can be used to open a custom GUIs menu. You can provide the manu name you want to open that is optional if you dont put any names first menu will be opened.​  
* **`/TT Help`** - Used to display a help page with all the commands. This command is dynamic meaning that it will only show help for the commands that player has permission for.​  
* **`/TT Reload`** - Used to reload the plugin.  
​