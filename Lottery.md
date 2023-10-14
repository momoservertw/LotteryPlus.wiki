Randomly select rewards and set rarity for them.  
Recommend use with [ItemJoin](https://www.spigotmc.org/resources/itemjoin.12661/) to create one use item.  
Or using with menu plugins like [ChestCommands](https://dev.bukkit.org/projects/chest-commands) or [BossShop]
(https://www.spigotmc.org/resources/bossshoppro-the-most-powerful-chest-gui-shop-menu-plugin.222/).  
> Lottery command: /lotteryplus lottery <groupName>
***
**Index:**  
- [Settings](#Settings)
- [Groups](#Groups)
  - [Chance Group](#Chance-Group)
  - [Lucky Block](#Lucky-Block)
- [Examples](#Examples)
***
## Settings
```
Settings:
  Log: true
  Features:
    Priority:
      defualt: 0
      vip: 1
      mvp: 2
```
* **Log** - Add logs when lottery.
* **Features**
  * **Priority** - The proportion of different player groups. Permission: `lotteryplus.lottery.group.groupName`
***
## Groups
```
lucky_ticket:
  Enable: false
  Rewards:
    Normal:
      Enable: true
      Chance: 0.8
      # Support custom commands. More information: https://github.com/momoservertw/CorePlus/wiki/Custom-Commands
      # Support placeholders. More information: https://github.com/momoservertw/CorePlus/wiki/PlaceHolders
      Commands:
        - "message: &eYou win iron_ingot x1 from luck ticket!{n}console: give %player% iron_ingot 1"
        - "message: &eYou win gold_ingot x1 from luck ticket!{n}console: give %player% gold_ingot 1"
        - "message: &eYou win some money from luck ticket!{n}console: money give %player% %random_number%100%"
    Rare:
      Enable: true
      Chance: 0.2
      Commands:
        - "broadcast: &a%player% &ewin iron_ingot x3 from luck ticket!{n}console: give %player% iron_ingot 3"
        - "broadcast: &a%player% &ewin gold_ingot x3 from luck ticket!{n}console: give %player% gold_ingot 3"
        - "broadcast: &a%player% &ewin $500 from luck ticket!{n}console: money give %player% 500"
```
* **lucky_ticket** - The group name. 
* **Normal** - The name of rarity group.
* **Chance** - The proportion of this reward rarity group. It will sum all rarity group's chance and random choose one of them based on the proportion.
* **Commands** - Random executed one of command in the list. More information: [Custom Command](https://github.com/momoservertw/LotteryPlus/wiki/Custom-Commands)

### Chance Group
If player is vip, he can get the higher chance to get rare rewards.  
> Permission: lotteryplus.lottery.group.GROUP  
```
lucky_head_ticket:
  Enable: false
  Rewards:
    online_players:
      Enable: true
      # Setting difference change for groups.
      # You have to set their "Priority" above.
      Chance:
        default: 0.9
        vip: 0.7
      Commands:
        - "message: &eYou win a random online player's head from luck head ticket{n}console: give %player% minecraft:player_head{SkullOwner:\"%random_player%\"} 1"
    staff:
      Enable: true
      Chance:
        default: 0.1
        vip: 0.3
      Commands:
        - "broadcast: &a%player% &ewin \"Momo_Darkness\"'s head from luck head ticket!{n}console: give %player% minecraft:player_head{SkullOwner:\"Momo_Darkness\"} 1"
```
* **Chance** - Setting difference change for groups. You have to set their "Priority" above.
***