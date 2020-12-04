**Index:**  
- [General](#General)
- [Lottery](https://github.com/momoservertw/EntityPlus/wiki/Lottery)
***
```
Config-Version: 1
Debugging: false
Check-Updates: true
```
* **Config-Version** - The configuration version.
* **Debugging** - To print the debug messages in console.
* **Check-Updates** - Check the plugin version and updates when server started.
***
# General
```
General:
  Settings:
    Features:
      Hook:
        Vault: true
        PlaceHolderAPI: true
  Custom-Commands:
    reward: "message: &6&lReward&c✤ &f%cmd_arg1%"
    awards: "message: &d✧ &f%cmd_arg1% &d✧"
    cgl: "broadcast: &6Congratulate &e%player% &6use &f%cmd_arg1% &8- &6Get the %cmd_arg2% &7<&f%cmd_arg3%&7>"
    money: "console: money give %player% %cmd_arg1%"
```
* **Settings**
  * **Hook** - The supported plugins. Changed these options need to restart the server. More information: [Dependence](https://github.com/momoservertw/LotteryPlus/wiki/Dependence)
* **Custom-Commands** - To send frequently used commands with placeholders.
` - "custom: congratulate, Lottery ticket, Jackpot, $10,000"`
***
# Lottery
Randomly select rewards and set rarity for them.  
Recommend use with ItemJoin to create one use item.  
Or using with menu plugins like ChestCommands or BossShop.  
More information: [Lottery](https://github.com/momoservertw/LotteryPlus/wiki/Lottery)  
***