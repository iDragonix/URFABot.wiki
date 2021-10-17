### 1.3.2 (17/10/2021)
* Fixed compatibility issues caused by updating discord.js version to v13
* New embed system, allowing easier modification of basic error/warning embeds across all scripts and cutting down amount of lines of code
* Fixed auto-reaction to messages system
* Fixed grammar typos in the error messages
* Fixed e!details command still checking for owned team property which has been removed
* Fixed e!stats command interpreting 0 value as empty, causing the bot to not send the stats embed
* e!wta10 and e!excertus now support image URLs

### 1.3.1 (17/10/2021)
* Rewrote the e!help command to feature pages
* Added new image manipulation commands: e!grind, e!valk, e!jamie
* Upgraded discord.js version from v12 to v13 and node.js version from 12 to 16

### 1.3 (16/10/2021)
* Added first image manipulation commands: e!wta10, e!excertus, e!pann
> * e!wta10 and e!excertus don't support image URLs yet, while e!pann and later commands do. This will be fixed shortly.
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