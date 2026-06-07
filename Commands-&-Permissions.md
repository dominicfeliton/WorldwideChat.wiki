# Commands and Permissions (v1.50)

`[required argument]    (optional argument)`

## Player Commands

| Command | Permissions | Aliases | Description |
|---|---|---|---|
| `/wwc` | `worldwidechat.wwc` | `worldwidechat` | Prints the current WorldwideChat version. |
| `/wwcr` | `worldwidechat.wwcr` | `wwcreload`, `translatereload` | Reloads WorldwideChat. |
| `/wwcc` | `worldwidechat.wwcc` | `wwcconfiguration`, `translateconfiguration` | Opens the configuration GUI. |
| `/wwcg (language-in) (language-out)` | `worldwidechat.wwcg` | `wwcglobal`, `gtranslate`, `translateglobal` | Enables chat translation globally. |
| `/wwct (playerName) (language-in) (language-out)` | `worldwidechat.wwct` | `wwctranslate`, `translate` | Enables chat translation for yourself or a specific player. |
| `/wwcl (playerName) (language)` | `worldwidechat.wwcl` | `wwclocalize`, `translatelocalize` | Sets the plugin localization for yourself or a player. |
| `/wwcts (playerName)` | `worldwidechat.wwcts` | `wwctranslatesign`, `translatesign` | Toggles sign translation, including DecentHolograms. |
| `/wwctb (playerName)` | `worldwidechat.wwctb` | `wwctranslatebook`, `translatebook` | Toggles written book translation. |
| `/wwcti (playerName)` | `worldwidechat.wwcti` | `wwctranslateitem`, `translateitem` | Toggles item translation. |
| `/wwcte (playerName)` | `worldwidechat.wwcte` | `wwctranslateentity`, `translateentity` | Toggles entity translation, including Citizens NPCs. |
| `/wwctci (playerName)` | `worldwidechat.wwctci` | `wwctranslatechatincoming`, `translatechatincoming` | Toggles incoming chat translation. |
| `/wwctco (playerName)` | `worldwidechat.wwctco` | `wwctranslatechatoutgoing`, `translatechatoutgoing` | Toggles outgoing chat translation. |
| `/wwctrl (playerName) (delay)` | `worldwidechat.wwctrl` | `wwctranslateratelimit`, `translateratelimit` | Sets or clears a personal rate limit. |
| `/wwcs (playerName)` | `worldwidechat.wwcs` | `wwctranslatestats`, `translatestats` | Fetches translation stats for a player. |
| `/wwcd [cache/checkdb/save/debugenv/reset] (args)` | `worldwidechat.wwcd` | `wwcdebug`, `translatedebug` | Debug helper for cache, storage status, saves, debug mode, and full reset. |

## Extra Permissions

| Permission | Description |
|---|---|
| `worldwidechat.chatupdate` | Lets WorldwideChat notify you on login if an update is available. |
| `worldwidechat.wwct.otherplayers` | Lets you use `/wwct` on other players. |
| `worldwidechat.wwcl.otherplayers` | Lets you use `/wwcl` on other players. |
| `worldwidechat.wwctb.otherplayers` | Lets you use `/wwctb` on other players. |
| `worldwidechat.wwcts.otherplayers` | Lets you use `/wwcts` on other players. |
| `worldwidechat.wwcti.otherplayers` | Lets you use `/wwcti` on other players. |
| `worldwidechat.wwcte.otherplayers` | Lets you use `/wwcte` on other players. |
| `worldwidechat.wwctci.otherplayers` | Lets you use `/wwctci` on other players. |
| `worldwidechat.wwctco.otherplayers` | Lets you use `/wwctco` on other players. |
| `worldwidechat.ratelimit.###` | Sets a rate limit on a user or group; replace `###` with the delay in seconds. |
| `worldwidechat.ratelimit.exempt` | Exempts a user or group from personal and global rate limits. |
| `worldwidechat.blacklist.exempt` | Exempts a user or group from the blacklist. |

## Command Examples

| Command | Description |
|---|---|
| `/wwcc` | Opens the configuration GUI. |
| `/wwcg` | Opens the global chat GUI. |
| `/wwcg English` | Converts detected global chat to English. |
| `/wwcg es en` | Converts detected Spanish global chat to English. |
| `/wwcg stop` | Stops global chat translation. |
| `/wwct` | Opens your translation GUI. |
| `/wwct Gamer445` | Opens Gamer445's translation GUI. |
| `/wwct English` | Converts any supported source language to English. |
| `/wwct en es` | Converts your English chat to Spanish. |
| `/wwct Gamer445 en` | Converts Gamer445's chat to English. |
| `/wwct Gamer445 English es` | Converts Gamer445's English chat to Spanish. |
| `/wwct stop` | Stops your current chat translation session. |
| `/wwct Gamer445 stop` | Stops Gamer445's current chat translation session. Requires `worldwidechat.wwct.otherplayers` unless Gamer445 is you. |
| `/wwcl en` | Sets your localization to English. |
| `/wwcl Gamer445 es` | Sets Gamer445's localization to Spanish. |
| `/wwcl` | Resets your localization to the server default. |
| `/wwcl Gamer445` | Resets Gamer445's localization to the server default. |
| `/wwcts` | Toggles your ability to translate signs by right-clicking them. |
| `/wwcts Gamer445` | Toggles Gamer445's sign translation. |
| `/wwctb` | Toggles your ability to translate written books by right-clicking while holding them. |
| `/wwctb Gamer445` | Toggles Gamer445's written book translation. |
| `/wwcti` | Toggles your ability to translate items by right-clicking while holding them. |
| `/wwcti Gamer445` | Toggles Gamer445's item translation. |
| `/wwcte` | Toggles your ability to translate entities by right-clicking them. |
| `/wwcte Gamer445` | Toggles Gamer445's entity translation. |
| `/wwctci` | Toggles your incoming chat translation. |
| `/wwctci Gamer445` | Toggles Gamer445's incoming chat translation. |
| `/wwctco` | Toggles your outgoing chat translation. |
| `/wwctco Gamer445` | Toggles Gamer445's outgoing chat translation. |
| `/wwctrl` | Clears your existing rate limit. |
| `/wwctrl 5` | Sets your own rate limit to 5 seconds per translation. |
| `/wwctrl Gamer445` | Clears Gamer445's existing rate limit. |
| `/wwctrl Gamer445 5` | Sets Gamer445's rate limit to 5 seconds per translation. |
| `/wwcs` | Gets your stats. |
| `/wwcs Gamer445` | Gets Gamer445's stats. |
| `/wwcd cache` | Shows translation cache contents, capped at 100 displayed terms. |
| `/wwcd cache clear` | Clears the translation cache. |
| `/wwcd checkdb` | Reports the latest SQL, PostgreSQL, or MongoDB storage migration status. |
| `/wwcd save` | Force-saves translators, player records, and persistent cache data to the active storage backend. |
| `/wwcd debugenv enable` | Enables the debug environment. Generally do not use this unless requested for troubleshooting. |
| `/wwcd debugenv disable` | Disables the debug environment. |
| `/wwcd reset` | Shows the full data reset warning. |
| `/wwcd reset confirm` | Resets all WorldwideChat data and reloads the plugin. |
