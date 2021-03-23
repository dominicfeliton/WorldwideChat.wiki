## Plugin Configuration Files
### config.yml
config.yml is where the "main" settings of the plugin go. There is an explanation for each option inside the file.
### messages-XX.yml
messages-XX.yml is where all plugin messages are stored. We need help translating this to other languages (ironic), so please feel free to submit a PR! Just make sure you only change the things in quotes, and nothing else. Otherwise the plugin won't be able to find its messages.
## /corrupted/
Where corrupted playerdata of any kind is sent before deletion on the plugin's next load. Don't keep anything important in here!
## /data/
### ${PLAYER_UUID}.yml
Where data on each player who is actively translating is stored. Allows for settings per player persistence across server reboots, restarts, and reloads.
## /stats/
### ${PLAYER_UUID}.yml
Where statistics (/wwcs) regarding each player who has ever used WWC is stored. Can be cleared by simply deleting the desired file and reloading the plugin.
