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
    Lucky-Block: false
    Priority:
      defualt: 0
      vip: 1
      mvp: 2
```
* **Log** - Add logs when lottery.
* **Features**
  * **Lucky-Block** - Executing lottery when player broke a lucky block.
  * **Priority** - The proportion of different player groups. Permission: `lotteryplus.lottery.group.groupName`
***
## Groups
```
ticket:
  Enable: false
  Groups:
    Normal:
      Enable: true
      Chance: 0.5
      Commands:
        - "message: You win iron_ingot x16.{n}console: give %player% iron_ingot 16"
        - "message: You win gold_inot x16.{n}console: give %player% gold_inot 16"
        - "message: You win iron_ingot x16.{n}console: money give %player% %random_number%500%"
    Rare:
      Enable: true
      Chance: 0.375
      Commands:
        - "broadcast: %player% win iron_ingot x16.{n}console: give %player% iron_ingot 32"
        - "broadcast: %player% win gold_inot x16.{n}console: give %player% gold_inot 32"
        - "broadcast: %player% win iron_ingot x16.{n}console: money give %player% %random_number%1000%"
```
* **ticket** - The group name. 
* **Normal** - The name of rarity group.
* **Chance** - The proportion of this reward rarity group. It will sum all rarity group's chance and random choose one of them based on the proportion.
* **Commands** - Random executed one of command in the list. More information: [Custom Command](https://github.com/momoservertw/LotteryPlus/wiki/Custom-Commands)

### Chance Group
If player has special group chance, he can get the higher chance to get a rare reward.  
> Permission: lotteryplus.lottery.group.GROUP  
```
random_head:
  Enable: false
  Groups:
    online_players:
      Enable: true
      # Setting difference change for groups.
      # You have to set their "Priority" above.
      Chance:
        default: 0.70
        vip: 0.65
      Commands:
        - "console: give %player% minecraft:player_head{SkullOwner:\"%random_player%\"} 1"
```
* **Chance** - Setting difference change for groups. You have to set their "Priority" above.

### Lucky Block
 Executing lottery when player break a lucky block. Currently "Custom-Skull" is supported through textures.  
```

lucky_block:
  Enable: false
  Settings:
    Lucky-Block:
      # Executing lottery when player break a skull with this textures.
      Skull-Textures: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNzlkMWVmNGMxNTNiZGU4YTdiMDhmOTJjMGM0Yjc5ZmRjMmZjYjU3ZjgzYTMxYTgyMjljNjJhYzc1ZjFmMGEzMSJ9fX0="
  Groups:
    Normal:
      Enable: true
      Chance: 0.8
      Commands:
        - "custom: awards, Normal award{n}console: give %player% IRON_INGOT 1;"
```
* **Settings**
  * **Lucky-Block**
    * **Skull-Textures** - Executing lottery when player break a skull with this textures. More skull(copy the Value): [Minecraft Heads](https://minecraft-heads.com/custom-heads)
***