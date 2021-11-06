### 1.4.1 (6/11/2021)
* Leaderboards aren't messed up anymore after the stats array update and they should show correct data now

### 1.4 (3/11/2021)
* EFF Bot is once again URFA Bot
* Changed prefix from e! to u!
* Stats have turned into an array instead of being 5 separate values in the database for efficiency
* Fixed u!teaminfo command
* Discord.js pagination package doesn't remove itself after changing version number anymore
* Removed u!jamie and u!excertus command (they were more EFF specific)

### 1.3.4 (19/10/2021)
* Added missing dimes/tackles/saves leaderboards
* Started working on rewriting e!teaminfo command which somehow managed to break few hours after 1.3.3 update and none of the fixes worked

### 1.3.3 (18/10/2021)
* Readded the leaderboard command, removed split into MainGame and UTG/ETG leaderboards
* Removed excessive data from the bot's database
* Fixed internal e!change functions referencing to removed permissions, causing an error
* Changed e!help embed colour from old yellow (currently used in warning embeds) to bronze
* Attempted to fix pagination package removing itself every time version number is changed (but failed)

### 1.3.2 (17/10/2021)
* Fixed compatibility issues caused by updating discord.js and mongoose
* New embed system, allowing easier modification of basic error/warning embeds across all scripts and cutting down amount of lines of code
* Fixed auto-reaction to messages system
* Fixed grammar typos in the error messages
* Fixed e!details command still checking for owned team property which has been removed
* Fixed e!stats command interpreting 0 value as empty, causing the bot to not send the stats embed
* e!wta10 and e!excertus now support image URLs

### 1.3.1 (17/10/2021)
* Rewrote the e!help command to feature pages
* Added new image manipulation commands: e!grind, e!valk, e!jamie
* Upgraded discord.js version from v12 to v13, node.js version from 12.x to 16.x and mongoose version from 5.x to 6.x

### 1.3 (16/10/2021)
* Added first image manipulation commands: e!wta10, e!excertus, e!pann
* Fixed an issue with e!stats where team's ID would be displayed rather than team's name.

### 1.2.3 (13/10/2021)
* Updated team names once again
* Updated server.js to properly handle update requests sent after player leaves a game

### 1.2.2 (24/09/2021)
* Updated team names

### 1.2.1 (09/09/2021)
* Bug fixes to the e!change command

### 1.2 (20/08/2021)
* Initial release after rebranding the bot.