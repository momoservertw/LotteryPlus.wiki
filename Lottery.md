Randomly select rewards and set rarity for them.  
Recommend use with [ItemJoin](https://www.spigotmc.org/resources/itemjoin.12661/) to create one use item.  
Or using with menu plugins like ChestCommands or BossShop.  

***
**Index:**  
- [Settings](#Settings)
- [Groups](#Groups)
- [Examples](#Examples)
***
## Settings
```
Settings:
  Log:
    Enable: true
    New-File: false
    To-Zip: true
```
* **Log**
  * **Enable** - Adding lottery succeed log in plugin folder "lotteryLogs".
  * **New-File** - Creating new file if the modified date is difference.
  * **To-Zip** - Compressing the older file.
***
## Groups
> Command: /lotteryplus lottery GRUOP
```
Groups:
  ticket:
    Enable: true
    Normal:
      Enable: true
      Chance: 0.5
      Commands:
        - "message: &6&lReward&c✤ &fNormal award;console: give %player% IRON_INGOT 16"
        - "message: &6&lReward&c✤ &fNormal award;console: give %player% GOLD_INGOT 8"
        - "message: &6&lReward&c✤ &fNormal award;console: money give %player% %random_number%500%"
    Rare:
      Enable: true
      Chance: 0.375
      Commands:
        - "message: &6&lReward&c✤ &fNormal award;console: give %player% IRON_INGOT 32"
        - "message: &6&lReward&c✤ &fNormal award;console: give %player% GOLD_INGOT 16"
        - "message: &6&lReward&c✤ &fRare award;console: money give %player% 1000"
    Super-Rare:
      Enable: true
      Chance: 0.06
      Commands:
        - "message: &6&lReward&c✤ &fNormal award;console: give %player% IRON_INGOT 64"
        - "message: &6&lReward&c✤ &fNormal award;console: give %player% GOLD_INGOT 32"
        - "message: &6&lReward&c✤ &fSuper Rare award;console: money give %player% 3000"
    Ultra-Rare:
      Enable: true
      Chance: 0.03
      Commands:
        - "message: &6&lReward&c✤ &fNormal award;console: give %player% DIAMOND 1"
        - "message: &6&lReward&c✤ &fNormal award;console: give %player% GOLD_INGOT 64"
        - "message: &6&lReward&c✤ &fUltra Rare award;console: money give %player% 10000"
```
* **ticket** - The group name. 
* **Normal** - The name of this reward rarity group.
* **Chance** - The proportion of this reward rarity group. It will sum all rarity group's chance and random choose one of them based on the proportion.
* **Commands** - Random executed one of command in the list. More information: [Custom Command](https://github.com/momoservertw/LotteryPlus/wiki/Custom-Commands)
***
## Examples
### 1. Random Head
```
head_random:
  Enable: true
  online:
    Enable: true
    Chance: 20
    Commands:
      - 'custom: cgl, Random Head, Online Players, Player Head;console: give %player% minecraft:player_head{SkullOwner:"%random_player%"} 1'
  staff:
    Enable: true
    Chance: 6
    Commands:
      - 'custom: cgl, Random Head, Staff, yoyo880603s Head;console: give %player% minecraft:player_head{SkullOwner:"yoyo880603"} 1'
      - 'custom: cgl, Random Head, Staff, PTL_piepiepigs Head;console: give %player% minecraft:player_head{SkullOwner:"PTL_piepiepig"} 1'
      - 'custom: cgl, Random Head, Staff, LOTT_0s Head;console: give %player% minecraft:player_head{SkullOwner:"LOTT_0"} 1'
      - 'custom: cgl, Random Head, Staff, PowLim_Deitys Head;console: give %player% minecraft:player_head{SkullOwner:"PowLim_Deity"} 1'
  owner:
    Enable: true
    Chance: 2
    Commands:
      - 'custom: cgl, Random Head, Server Owner, AllByes Head;console: give %player% minecraft:player_head{SkullOwner:"AllBye"} 1'
      - 'custom: cgl, Random Head, Server Owner, huangge0513s Head;console: give %player% minecraft:player_head{SkullOwner:"huangge0513"} 1'
```
***