## Install setup for the plugin

### Install setup for a single Spigot server

1. Buy the plugin.
2. Put the `jar` in the `plugins` folder of your server.
3. Start the server.
4. Thats it the plugin will load and generate everything else.

### Install setup for plugin for the Bungeecord network

1. Buy the plugin.
2. Put the `jar` on all of the backend servers in the `plugins` folder.
3. Change the database-type field in the config file to MySQL on all of the servers.
4. Set login info for the database on all the backend servers, make sure its exactly the same.
5. Start the server.
6. Thats it your backend servers are now linked to a single database.

_You have to use `MySQL` database type if you wish to link all the backend servers on your network._  
_You need to have Java 8 or higher in order for plugin to work properly regardless of the setup you are using._  

## Creating a sign menu

To create a sign menu all you need to do is write `[TokenMenu]` on the `line 2` and put name of the menu on the `line 3` and thats it.  
You can configure the display layout of the sign in the config file by changing the following config values(the menu creating process above still remains unchanged).  
> `sign-menu-1: '---------------'`  
> `sign-menu-2: '> Click to open <'`  
> `sign-menu-3: '%menuName%'`  
> `sign-menu-4: '---------------'`  

## Tokens awarding per group

If you wish for the players with specific groups to receive different amount of tokens instead of the default value you can configure that for each group in the config file. In order to do that you need to follow the following steps.  

1. Create a child value under the `tokens-per-rank` field and name same as the group you wish to change the tokens amount.
2. Add `: ` after the name and insert the amount you with for that group to receive instead of the default amount.
3. In the permission plugin of your choosing add the following permission for that group `time-token.group.<GroupName>`.  

<br>

_Note: Default group does not need `time-token.group.<GroupName>` permission because if the plugin cant find the said permission it will award players of that group the default amount of tokens._


## How to use execute command

If you have mapped child value for command in the config file under the `commands` value like this for example:  
`give5000: eco give %playerName% 5000`  

And you wanted to give players option to exchange `5 tokens` for `5000 currency`. You would use the following command as execution for it:  
`/TT Execute <PlayerName> 5 give5000`  

This command can be used with `%playerName%` placeholder if you are using it in combination with some plugin that can execute commands on various actions like Item clicked in inventory, Sign clicked, Villager clicked, etc.