# Plugin Configuration Files (v1.7.0)
### config.yml
config.yml is where the "main" settings of the plugin go. An explanation for each option can be found [here](https://github.com/3xpl0itz/WorldwideChat/wiki/Default-Explained-config.yml).
### messages-XX.yml
messages-XX.yml is where all plugin messages are stored. XX is the internal lang code. An explanation for configurable options can be found [here](https://github.com/3xpl0itz/WorldwideChat/wiki/Default-Explained-messages-XX.yml).
## /corrupted/
Where corrupted playerdata of any kind is sent before deletion on the plugin's next load. Don't keep anything important in here!
## /data/
### ${PLAYER_UUID}.yml
Where data on each player who is actively translating is stored. Allows for settings per player persistence across server reboots, restarts, and reloads.
## /stats/
### ${PLAYER_UUID}.yml
Where statistics (/wwcs) regarding each player who has ever used WWC is stored. Can be cleared by simply deleting the desired file and reloading the plugin.
