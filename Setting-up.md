To run then bot make sure you have .NET Core 3.1 runtime on your PC.
To set things up you will need to follow next steps:
### Step 0: (Optional) Build project from source code
You can build bot by following this [instructions](https://github.com/N0D4N/PaperMalKing/wiki/Compile-&-Build) otherwise just download [latest release](https://github.com/N0D4N/PaperMalKing/releases/latest).
### Step 1: Setting up database
Paper Mal King use SQLite as database so you can use empty database that comes with every release

OR

You can set up database yourself.  
[Download](https://www.sqlite.org/download.html) SQLite to your PC, unzip it and move to that folder, than open there CMD prompt and execute `sqlite3 mm.db < init_create.sql`. This will create empty `mm.db` file that can be used as database for Paper Mal King. Of course you can rename it to anything you wish.
### Step 2: Create Discord bot
Go to [Discord developers page](https://discordapp.com/developers/applications/) and create there new application.
Give it a name and icon and press Save changes button, then move to Bot tab and press Add bot button. Give bot a name you want and avatar that will be displayed in Discord, then press Save changes. Copy token from Bot tab and save it somewhere it will be used when we fill config. 
After this go to Oauth2 tab check `bot`, copy the link below it and open this link. Invite bot to guild where it will post updates. If you can't see guild you want - make sure you have `Manage server` permission in this guild.
### Step 3: Fill the config file
Open `config.example.json` and follow next steps:
* Place your Discord bot token next to `"Token"`;
* Place your bot name next to `"LogName"`;
* If you want other than watching activity type in bot status - place, 0 for "playing" or 3 for "listening" activity type, next to `"ActivityType"`;
* Place text that will be displayed in bot's activity next to `"PresenceText"`;
* Place desired prefixes for bot's commands next to `"Prefixes"`;
* Place path to your database file(either absolute or relational) next to `"ConnectionString"` so it will look like `Data Source=path-to-db.db`;
* Save `config.example.json` and rename it to `config.json`.   

And you are ready to go.  
### Step 4: Start the bot
Start the bot by executing `PaperMalKing.exe` or calling `dotnet PaperMalKing.dll` in your console. If everything went fine - bot should work, and you can proceed to the next step - configuring bot in your guild.