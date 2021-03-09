# Commands and Permissions
## Player commands
`[required argument]    (optional argument)`

| Command                    | Permission                                                        | Description                                                 |
|----------------------------|-------------------------------------------------------------------|-------------------------------------------------------------|
| /wwc           | worldwidechat.wwc          | Prints WorldwideChat version.                                       |
| /wwcr        | worldwidechat.wwcr                                                              | Reloads WorldwideChat.                 |
| /wwcg (language-code-in) [language-code-out] | worldwidechat.wwcg | Enables chat translation to another language globally.                   |
| /wwct (playerName) (language-code-in) [language-code-out]  | worldwidechat.wwct                                                             | Enables chat translation to a certain language, either for you or a specific player.                                               |
## Extra Permissions
| Permission                                                        | Description                                               
|-------------------------------------------------------------------|-------------------------------------------------------------|
| worldwidechat.wwctotherplayers           | Lets you use /wwct (playerName) rather than just on yourself.          |
| worldwidechat.chatupdate                 | Lets WorldwideChat notify you on login if an update is available.       |
## Command Examples
| Command                    | Description              |
|----------------------------|-------------------------------------------------------------------|
| /wwcg en | Converts whatever is detected by the API in global chat to English. |
| /wwcg es en | Converts detected Spanish in global chat to English. |
| /wwct en | Converts whatever you say that is detected by the API to English. |
| /wwct en es | Converts all English you chat to Spanish. |
| /wwct Gamer445 en | Converts all of Gamer445's chat to English. |
| /wwct Gamer445 en es | Converts all of Gamer445's chat in English to Spanish. |