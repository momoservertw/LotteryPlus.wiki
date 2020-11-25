Commands can be executed by following types.  
Support [Placeholders](https://github.com/momoservertw/EntityPlus/wiki/Placeholders).
| Type | Depiction | Example |
| :---: | --- | --- |
| print | Sends the message to console. | print: Print message |  
| broadcast | Sends the message to all players. | broadcast: Broadcast message |  
| console | Executes the command by server. | console: say Console command |  
| bungee | Executes BungeeCord command. | bungee: alert Bungee command |  
| log | Create log file in the plugin folder "Logs" | log: Log |  
| log-custom | Create log file based on the setting in config.yml. More information: [Custom Log]() | log-custom: Log |  
***
When the command has a target.  
| Type | Depiction | Example |
| :---: | --- | --- |  
| message | Sends message to player. | message: Message |  
| player | Executes the player command. | player: msg %player% Player command |  
| chat | Executes the player | chat: hi |
| op | Executes the player command as operator. It will bypass that command permission. | op: give %player% stick |  
***
When the command has multiple targets.  
| Type | Depiction | Example |
| :---: | --- | --- |  
| all-COMMAND_TYPE | Executes commands for every target. | all-message: Message |  
***
## Custom command
To send frequently used commands with placeholders. 
> PlaceHolders: %cmd_arg1%, %cmd_arg2%, %cmd_arg3%, %cmd_arg4%...
```
General:
  Custom-Commands:
    reward: "message: &6&lReward&c✤ &f%cmd_arg1%"
    awards: "message: &d✧ &f%cmd_arg1% &d✧"
    cgl: "broadcast: &6Congratulate &e%player% &6use &f%cmd_arg1% &8- &6Get the %cmd_arg2% &7<&f%cmd_arg3%&7>"
    money: "console: money give %player% %cmd_arg1%"
```
```
Commands:
  - "custom: reward, Diamond"
  - "custom: awards, Normal award"
  - "custom: cgl, Lottery ticket, Jackpot, $10,000"
  - "custom: money, 1000"
```
***