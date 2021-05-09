# Commands and Permissions
## Player commands
`[required argument]    (optional argument)`

| Command                    | Permissions |  Aliases                                                        | Description           |                                      
----------------------------|----------------------|---------------------------------------------|-------------------------------------------------------------|
| /wwc           | worldwidechat.wwc    |   worldwidechat | Prints current WorldwideChat version.    |
| /wwcr        | worldwidechat.wwcr    |    wwcreload, translatereload     | Reloads WorldwideChat.                 |
| /wwcc | worldwidechat.wwcc    |  wwcconfiguration, translateconfiguration  | Opens up the Configuration GUI. |
| /wwcg (language-in) (language-out) | worldwidechat.wwcg |    wwcglobal, gtranslate    | Enables chat translation to another language globally.             |
| /wwct (playerName) (language-in) (language-out)  | worldwidechat.wwct |   wwctranslate, translate   | Enables chat translation to a certain language, either for you or a specific player.                                               |
| /wwcts (playerName) | worldwidechat.wwcts |  wwctranslatesign, translatesign  | Enables sign translation for you or another player. |
| /wwctb (playerName) | worldwidechat.wwctb |  wwctranslatebook, translatebook  | Enables written book translation for you or another player. |
| /wwcrl (playerName) (delay) | worldwidechat.wwcrl    |  wwcratelimit, translateratelimit  | Sets a rate limit for the specified user. |
| /wwcs (playerName) | worldwidechat.wwcs    |  wwctranslatestats, translatestats  | Fetches translation stats for a certain player. |


## Extra Permissions
| Permission                                                        | Description                                               
|-------------------------------------------------------------------|-------------------------------------------------------------|
| worldwidechat.chatupdate                 | Lets WorldwideChat notify you on login if an update is available.       |
| worldwidechat.wwct.otherplayers           | Lets you use /wwct (playerName) rather than just on yourself.          |
| worldwidechat.wwctb.otherplayers         | Lets you use /wwctb (playerName) rather than just on yourself.         |
| worldwidechat.wwcts.otherplayers         | Lets you use /wwctb (playerName) rather than just on yourself.         |
| worldwidechat.ratelimit.### | Sets a ratelimit on a specified user or group with this permission, with the ### being the time, in seconds, between translations. |
| worldwidechat.ratelimit.exempt | Exempts a user or group from rate limits, both personally and globally. |

## Command Examples
| Command                    | Description              |
|----------------------------|-------------------------------------------------------------------|
| /wwcc | Opens up the configuration GUI. |
| /wwcg | Opens up the global chat GUI.|
| /wwcg English | Converts whatever is detected by the API in global chat to English. |
| /wwcg es en | Converts detected Spanish in global chat to English. |
| /wwct | Opens up your translation GUI. |
| /wwct Gamer445 | Opens up the translation GUI of Gamer445. |
| /wwct English | Converts any supported source language to English. |
| /wwct en es | Converts all the English you chat to Spanish. |
| /wwct Gamer445 en | Converts all of Gamer445's chat to English. |
| /wwct Gamer445 English es | Converts all of Gamer445's chat in English to Spanish. |
| /wwcts | Toggles your ability to translate signs by right-clicking on them.|
| /wwcts Gamer445 | Toggles Gamer445's ability to translate all signs by right-clicking on them. |
| /wwctb | Toggles your ability to translate books by right-clicking while holding them.|
| /wwctb Gamer445 | Toggles Gamer445's ability to translate all written books by right-clicking while holding them. |
| /wwcrl | Clears your existing rate limit. |
| /wwcrl 5 | Sets your own rate limit to 5 seconds per translation. |
| /wwcrl Gamer445 | Clears Gamer445's existing rate limit. |
| /wwcrl Gamer445 5 | Sets Gamer445's rate limit to 5 seconds per translation. |
| /wwcs | Gets your stats.|
| /wwcs Gamer445 | Gets Gamer445's stats. |