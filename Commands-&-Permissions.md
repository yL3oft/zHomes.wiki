# WIKI MOVED: https://docs.yleoft.me/zhomes
(Old one is still available, but won't be updated)
# Commands
## /sethome (Home)
* **Permission:** `zhomes.commands.sethome` (Default: true)
* **Description:** Sets a home for the player, can be acessed via [/home](https://github.com/yL3oft/zHomes/wiki/Commands-&-Permission#home-home--playerhome)
## /delhome (Home | [Player:Home])
* **Permission:** `zhomes.commands.delhome` (Default: true)
* **Permission Others:** `zhomes.commands.delhome.others` (Default: op)
* **Description:** Deletes a home for the player
## /home (Home | [Player:Home])
* **Permission:** `zhomes.commands.home` (Default: true)
* **Permission Others:** `zhomes.commands.home.others` (Default: op)
* **Description:** Teleports the player to a home
## /homes [Player]
* **Permission:** `zhomes.commands.homes` (Default: true)
* **Permission Others:** `zhomes.commands.homes.others` (Default: op)
* **Description:** List all of the player's homes
## /zhomes (reload|rl)
* **Permission:** `zhomes.commands.zhomes.reload` (Default: op)
* **Description:** Reload the plugin
## /zhomes converter
* **Permission:** `zhomes.commands.zhomes.converter` (Default: op)
* **Description:** Use to convert data from a place to another (Ex: Sqlite to Mysql or Essentials to zHomes)
### Convertion Types
| Command | From | To |
| ------- | ---- | -- |
| /zhomes converter sqlitetoh2 | SqLite | H2Database |
| /zhomes converter sqlitetomysql | SqLite | MySQL |
| /zhomes converter sqlitetomariadb | SqLite | MariaDB |
| /zhomes converter mysqltosqlite | MySQL | SqLite |
| /zhomes converter mysqltoh2 | MySQL | H2Database |
| /zhomes converter mariadbtosqlite | MariaDB | SQLite |
| /zhomes converter mariadbtoh2 | MariaDB | H2Database |
| /zhomes converter h2tosqlite | H2Database | SQLite |
| /zhomes converter h2tomysql | H2Database | MySQL |
| /zhomes converter h2tomariadb | H2Database | MariaDB |
| /zhomes converter essentials | [Essentials Plugin](https://essentialsx.net/downloads.html) | Current database |
| /zhomes converter sethome | [SetHome Plugin](https://www.spigotmc.org/resources/set-home.32748/) | Current database |
| /zhomes converter ultimatehomes | [UltimateHomes Plugin](https://www.spigotmc.org/resources/%E3%80%90ultimatehomes%E3%80%91-highly-configurable-player-sethome-system-1-8-1-21.64210/) | Current database |
| /zhomes converter xhomes| [Xhomes Plugin](https://www.spigotmc.org/resources/xhomes.120062/) | Current database |

# Permissions
| Permission | Use |
| ---------- | --- |
| zhomes.bypass.dimensionalteleportation | Bypass the dimensional teleportation option |