Commands can be executed by following types.  
Support [Placeholders](https://github.com/momoservertw/EntityPlus/wiki/Placeholders).
| Type | Depiction | Example |
| --- | --- | --- |
| log | Sends the message to console. | log: Log |  
| broadcast | Sends the message to all players. | broadcast: Broadcast message |  
| console | Executes the command by server. | console: say Console command |
| bungee | Executes BungeeCord command. | bungee: alert Bungee command |  
***
When the command has a target.
| Type | Depiction | Example |
| --- | --- | --- |  
| player | Executes the player command. | player: msg %player% Player command |  
| chat | Executes the player | chat: hi |
| op | Executes the player command as operator. It will bypass that command permission. | op: give %player% stick |  
| message | Sends message to player. | message: Message |  
***
## Custom command
To set the command's title for placeholder %cmd_title%.

```
Commands:
  - console:Title1: say hi
  - player:Title2: msg %player% Player command |  
```

***
### Example
```
Commands:
  - "log: Log"
  - "player: msg %player% Player command"
  - 'console: say Console command'
  - 'broadcast: Broadcast message'
```
***