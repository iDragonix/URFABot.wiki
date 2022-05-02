### 2.0 (2/05/2022)
* All commands have been converted to slash commands
* New command handler
* Added "Live HoF" to the leaderboard command
* Removed ability to view "None" in teaminfo command (and hang the bot)
* Removed the referee list endpoints as they were not reliable enough
* Combined a bunch of fields in the details command
* Updated the staff list
* Fixed altcheck command
* Removed help command (as slash commands provide enough details)
* Fixed avatar thumbnails which disappeared as roblox suddenly removed image endpoints used by the bot from their site
* Added amount of groups and inventory open/closed check to the altcheck command
* Added a temporary solution to prevent crashing the bot by trying to rank a player without a database entry (the bot would still provide buttons to rank the player when they shouldn't be given at such case)
* Replaced the time convert function used to calculate playtime with a more versatile one with more units (such as weeks, months etc.)

### 1.4.5 (3/02/2022)
* Updated team names

### 1.4.4 (23/01/2022)
* Fixed bugs causing extreme lag and latency issues

### 1.4.3 (21/11/2021)
* Added u!skrub command

### 1.4.2 (15/11/2021)
* Updated team names once again
* Added APIs so the bot can process GET requests sent by Kohl's Admin in the Roblox places.

### 1.4.1 (6/11/2021)
* Leaderboards aren't messed up anymore after the stats array update and they should show correct data now

### 1.4 (3/11/2021)
* EFF Bot is once again URFA Bot
* Changed prefix from e! to u!
* Stats have turned into an array instead of being 5 separate values in the database for efficiency
* Fixed u!teaminfo command
* Fixed bot's status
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
* Initial release after rebranding the bot from URFA Bot to EFF Bot.
* Teams now use IDs rather than names so it's easier to change team's name once it rebrands.
* Removed noblox.js package from commands in which it was not needed anymore.

### 1.1.4 (28/07/2021)
* Bot logs don't randomly show up "undefined" for the database changes anymore
* Pre-1.1 bot has been stripped off ranking commands, and has been turned into a bot which can be invited by anyone to their server.

### 1.1.3 (24/07/2021)
* Updated altcheck command - the usernames are now spaced properly, added amount of friends, improved handling of banned players, looking up a player by his previous name returns the current name
* Time in stats command is now shown in days, hours and minutes rather than just hours and minutes.

### 1.1.2 (16/07/2021)
* Updated team names
* Added playtime category to leaderboard

### 1.1.1 (9/07/2021)
* Added commands and fixes which did not make it to launch day.

### 1.1 (8/07/2021)
* Full overhaul of the bot
* The bot uses a MongoDB database rather than storing information in Roblox groups. This allows to track player's team even if they leave the URFA group, also the bot is able to know which players own second careers, who is suspended etc.

### 1.0 (22/04/2021)
* SG Restart: all cards have been removed, currency has been reset, a team of card makers has been hired to rework the cards from ground up.

### 0.9 (7/04/2021)
* Soccer Guru test version: the bot now has a claim command which generates a random card and stores it in a database
* Added a test currency system

### 0.5 (30/01/2021)
* Added altcheck command, which displays account age, amount of followers and previous usernames.

### 0.0.4 (9/09/2020)
* Attempted to add altcheck command which did not work at all so the work on it has been scrapped.

### 0.0.3 (8/09/2020)
* There's now a confirmation prompt before ranking a player, the prompt also shows how many players will the rank have after the ranking operation.
* Rank commands have been merged into one command which accepts division as an argument
* Removed rank ID from success embed

### 0.0.2 (5/09/2020)
* Added support for multiple groups in separate commands
* Added commands which check how many players are in roles of main group and Division 1 group

### 0.0.1 (5/09/2020)
* ALPHA release, based on open source Qbot from devforum
* For now, the bot can rank players only in the main group.