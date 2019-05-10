Minecraft Duels Plugins is tested on 1.8.9 Spigot server.

## How to setup?
Drag and drop the .jar to your plugins folder. Start your server and then follow the instructions below.

1. /duels addarena name
2. /duels settings name
3. The GUI will guide you.

OR

1. /duels addarena name
2. /duels setspawn name
3. /duels setspawn1 name
4. /duels setspawn2 name
5. Done! Now you can join the arena.

## Permissions
| Commands | Permissions | Action |
| --- | --- | --- |
| `/duels` | duels.players | Opens up the Map Selector GUI |
| `/duels join <arena>` | duels.players | Join an arena |
| `/deuls leave` | duels.players | Leave the current game |
| `/duels top` | duels.players | Display top 3 players |
| `/duels reload` | duels.admin | Reload all the .yml files |
| `/duels addarena <name>` | duels.admin | Add a new arena |
| `/duels delarena <name>` | duels.admin | Remove arena |
| `/duels setspawn <name>` | duels.admin | Set the main spawn of the arena |
| `/duels setspawn1 <name>` | duels.admin | Set the player one spawn |
| `/duels setspawn2 <name>` | duels.admin | Set the player twospawn |
| `/duels settings <name>` | duels.admin | Open up a settings GUI for easy setup |
| `/duels help` | duels.help | List down all available commands |

## kits.yml example (Updated 8/5/2019 | d/m/y)
```yaml
# For Items: MATERIAL:AMOUNT:ITEM BYTES/DATA:ITEMS NAME:ENCHANEMENT-LVL (Enchanements is unlimited)
# For Armor: MATERIAL:NAME:ENCHANEMENT-LVL (Enchanements is unlimited)
default-kit: "default"
kits:
  default:
    display: "DIAMOND_SWORD:1:0:&cThis is a lore:&cThis is another lore"
    armor:
      - "DIAMOND_HELMET:&cHelmet:PROTECTION_ENVIRONMENTAL-4"
      - "DIAMOND_CHESTPLATE:&cChestplate:PROTECTION_ENVIRONMENTAL-4"
      - "DIAMOND_LEGGINGS:&c&lLeggings:PROTECTION_ENVIRONMENTAL-4"
      - "DIAMOND_BOOTS:&cNike:PROTECTION_ENVIRONMENTAL-4"
    items:
      - "DIAMOND_SWORD:1:0:&fThis is a Name:DAMAGE_ALL-1:DURABILITY-2"
      - "DIAMOND:64:0:&This is the name"
```



## message.yml (Updated 10/5/2019 | d/m/y)
```yaml
# You can use & for color codes.

# %player$ | %kit% | %killer% | %top1/2/3%
player:
  join: "&a%player% &fjoined the game."
  left: "&a%player% &fleft the game."
  already-ingame: "&cYou are already in a game."
  not-ingame: "&cYou are not ingame"
  death-msg: "&a&l%player% was rekt by %killer%"
  kit-select: "&aYou select %kit% as your kit."
  no-permissions: "&cYou have no permissions to execute this commands."
  top-3:
    - " "
    - "&a1. %top1%"
    - "&a2. %top2%"
    - "&a3. %top3%"
    - " "

arena:
  full: "&cThe arena is full!"
  not-setup: "&cArena has not been set up properly."

# %winner% | %time%
game:
  starting: "&aGame is starting..."
  start-countdown: "Game is starting in &a%time%&fs"
  ending: "Game will end in &c%time%&a"
  ending-no-winner: "&c&lTied! No on wins."
  win:
    - ""
    - "&aWinner: &c&l%winner%"
    - ""

# %arenaname% | %spawn%
admin:
  reloaded: "&cAll .yml has been reloaded! If you made changes on the arena, please reload/restart the server."
  arena-created: "&a%arenaname% has been made! Make sure to set them up /duels settings %arenaname%"
  arena-removed: "&c&l%arenaname% has been removed!"
  arena-already-exists: "&c%arenaname% already exists!"
  set-spawn: "&aSpawn for %spawn% has been set."
  arena-not-exists: "&cArena with the name %arenaname% does not exists!"
  location-not-set: "&cYou have not set the locations yet!"
```



## kits.yml (Updated 8/5/2019 | d/m/y)
```yaml
# For Items: MATERIAL:AMOUNT:ITEM BYTES/DATA:ITEMS NAME:ENCHANEMENT-LVL (Enchanements is unlimited)
# For Armor: MATERIAL:NAME:ENCHANEMENT-LVL (Enchanements is unlimited)
default-kit: "default"
kits:
  default:
    display: "DIAMOND_SWORD:1:0:&cThis is a lore:&cThis is another lore"
    armor:
      - "DIAMOND_HELMET:&cHelmet:PROTECTION_ENVIRONMENTAL-4"
      - "DIAMOND_CHESTPLATE:&cChestplate:PROTECTION_ENVIRONMENTAL-4"
      - "DIAMOND_LEGGINGS:&c&lLeggings:PROTECTION_ENVIRONMENTAL-4"
      - "DIAMOND_BOOTS:&cNike:PROTECTION_ENVIRONMENTAL-4"
    items:
      - "DIAMOND_SWORD:1:0:&fThis is a Name:DAMAGE_ALL-1:DURABILITY-2"
      - "DIAMOND:64:0:&This is the name"
```