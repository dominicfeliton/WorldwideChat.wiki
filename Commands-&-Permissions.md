# Commands and Permissions
## Player commands
`[required argument]    (optional argument)`

| Command                    | Permissions |  Aliases                                                        | Description           |                                      
----------------------------|----------------------|---------------------------------------------|-------------------------------------------------------------|
| /wwc           | worldwidechat.wwc    |   worldwidechat | Prints current WorldwideChat version.    |
| /wwcr        | worldwidechat.wwcr    |    wwcreload, translatereload     | Reloads WorldwideChat.                 |
| /wwcg (language-in) [language-out] | worldwidechat.wwcg |    wwcglobal, gtranslate    | Enables chat translation to another language globally.                   |
| /wwct (playerName) (language-in) [language-out]  | worldwidechat.wwct |   wwctranslate, translate   | Enables chat translation to a certain language, either for you or a specific player.                                               |
| /wwcts (playerName) | worldwidechat.wwcts |  wwctranslatesign, translatesign  | Enables sign translation for you or another player. |
| /wwctb (playerName) | worldwidechat.wwctb |  wwctranslatebook, translatebook  | Enables written book translation for you or another player. |
| /wwcs [playerName] | worldwidechat.wwcs    |  wwctranslatestats, translatestats  | Fetches translation stats for a certain player. |


## Extra Permissions
| Permission                                                        | Description                                               
|-------------------------------------------------------------------|-------------------------------------------------------------|
| worldwidechat.chatupdate                 | Lets WorldwideChat notify you on login if an update is available.       |
| worldwidechat.wwct.otherplayers           | Lets you use /wwct (playerName) rather than just on yourself.          |
| worldwidechat.wwctb.otherplayers         | Lets you use /wwctb (playerName) rather than just on yourself.         |
| worldwidechat.wwcts.otherplayers         | Lets you use /wwctb (playerName) rather than just on yourself.         |
## Command Examples
| Command                    | Description              |
|----------------------------|-------------------------------------------------------------------|
| /wwcg English | Converts whatever is detected by the API in global chat to English. |
| /wwcg es en | Converts detected Spanish in global chat to English. |
| /wwct English | Converts whatever you say that is detected by the API to English. |
| /wwct en es | Converts all English you chat to Spanish. |
| /wwct Gamer445 en | Converts all of Gamer445's chat to English. |
| /wwct Gamer445 English es | Converts all of Gamer445's chat in English to Spanish. |
| /wwcts Gamer445 | Allows Gamer445 to translate all signs by right-clicking on them. |
| /wwctb Gamer445 | Allows Gamer445 to translate all written books by right-clicking while holding them. |
| /wwcs Gamer445 | Gets various stats about Gamer445. |