# Getting Started
## Why should I self host Hana?
 * You can customize its look and feel to fit in your portal's aesthetic.
 * If the main Hana bot is down, yours will **not** be affected.
 * Your bot will also **not** be affected by the main bot's ratelimit issues since it is probably only used in your portal.

### Does self hosting Hana cost anything?
 * Self hosting a bot is like coding your own bot and keeping it online 24/7. Of course you can host it on your local pc, but it may be unstable and you need to keep your pc turned on 24/7.
 * There are paid services out there that provides a stable platform to keep the bot online, such as [DiscordBotHosting](https://www.discordbothosting.com/), [vultr](https://www.vultr.com/) or [DigitalOcean](https://www.digitalocean.com/). They usually cost a couple dollars per month and do accept common payment methods like [PayPal](https://www.paypal.com/my/home).
 * However, we understand that not all of us can handle a paid service. There are several freemium services that we can utilize in order to keep our bot online, such as [Repl.it](https://repl.it) and [Heroku](https://www.heroku.com/).

## Installation
### Operating Systems
As of writing this, Hana is proven to be able to work in the following operating systems:  
- MacOS 10.15.6  
- MacOS 11.0.1  
- Arch linux x86_64  

### How can I self host Hana?
1. Download the dependencies of this bot to your machine hosting the bot. It can be your pc or a VPS.
 	* We'll need [Python 3](https://www.python.org/downloads/) that allows us to use `pip`, Python's package manager.
 	* [Git](https://git-scm.com/downloads) in order to clone this repo.
 	* Install the [Discord.py library](https://github.com/Rapptz/discord.py) by running `pip install discord.py`. You can also run `python3 -m pip install discord.py` to ensure you are using the Python 3.0 version of the library.
2. Clone this repo by running `git clone https://github.com/UmaJenn/Hana.git` in a terminal. You should find a folder called `Hana` in the current working directory when you run the clone command. `cd` into the `Hana` folder.
3. Create a file called `.env`. This file will store the bot's initial settings.
4. Create a bot on [Discord's Developer Portal](https://discord.com/developers/applications) and obtain its token. Invite the bot to your server by seleting your application, go to OAuth2 after clicking the hamburger menu. Choose `bot` in the scopes menu and select Administrator under Bot Permissions. You should be able to see a link generated above the permissions. Copy that link and paste it to your browser's address bar then follow the prompted steps.

### Requirements
- [Python3](https://www.python.org/downloads/release/python-391/) - Download it here!
- [Git](https://git-scm.com/downloads) in order to clone this repo.
- [Discord.py library](https://github.com/Rapptz/discord.py). 
 	* Run `pip install discord.py` or `python3 -m pip install discord.py` in your terminal. 
 	* Run `pip install python-dotenv` as well. 
- Clone the repo with the [following command](https://github.com/UmaJenn/Hana/wiki/Selfhost#download)!

### Download 
- Clone with git. `git clone https://github.com/UmaJenn/Hana.git`
- Install `Discord.py` using `pip install discord.py` or `python3 -m pip install -U discord.py` to ensure that you've gotten the Python 3.0 version of the library. 
- Installing Dependencies.  
- `cd` into the folder where you cloned the git (or right click the folder and click `New Terminal at Folder` if you're in Mac).
- Run this in your terminal to get the dependencies the bot requires `python3 -m pip install -U -r requirements.txt`. 


### Setting up!
- Create a bot on [Discord's Developer Portal](https://discord.com/developers/applications) and obtain its token. 
 	* Invite the bot to your server by seleting your application, go to OAuth2 after clicking the hamburger menu. 
 	* Choose `bot` in the scopes menu and select Administrator under Bot Permissions. 
 	* You should be able to see a link generated above the permissions. 
 	* Copy that link and paste it to your browser's address bar then follow the prompted steps to invite your bot. 
- Copy the token and fill in the information needed into the `.env` file which should look like this.
```
DISCORD_TOKEN = insert-your-bot-token-here
```  
- Right after `DISCORD_TOKEN=`, paste the bot's token. It should look like `DISCORD_TOKEN = tokengoeshereabcde`. 
- Go to `config.json` and edit the following lines:
```
{
    "owners": "owner-id-only",
    "logging": "logging-channel-for-server-joins",
    "server": "insert-your-main-server-id",
    "prefix": ";",
    "activity": "games!"
}
```
- Paste your main account's user ID after `owners`, your portal ID after `server=`, a channel ID to log the bot joins in `logging`.
 	* Make sure that you put in your server id (an integer) so that the bot will listen to commands.
- Choose your own prefix for your bot, put it after `prefix`, as well as the bot's game activity after `activity=`.
- Close the `config.json` file run `main.py` file.
- Your bot is up! If you need the bot to be up 24/7, continue scrolling to the bottom.

### Inviting the bot
* Invite the bot to your server by selecting your application, go to OAuth2 after clicking the hamburger menu. 
* Choose `bot` in the scopes menu and select Administrator under Bot Permissions. 
* You should be able to see a link generated above the permissions. 
* Copy that link and paste it to your browser's address bar then follow the prompted steps to invite your bot. 


```

```

# Hosting Guide

## Hosting the bot on Repl.it
### Why should I need this guide?
* This guide is to continue to host the bot on for 24/7. 
* Although you can find a guide in many other websites, this guide specifies towards this particular bot's functioning.

### Does hosting the bot 24/7 through this method cost anything?
* No. For other hosting services such as through a VPS, they require some sort of payment which some of us may not be able to handle paid services. 
* For this method, we will be using [UptimeRobot](https://uptimerobot.com/).

### Setting up
* Register your account like any other website. It's free. 
1. You will notice a small window saying `Your bot is alive!`. 
     * Copy the `repl.co` link. It is known as the server link.
1. Click on the `New Monitor` Button. 
2. Choose `HTTP(S)` Monitor Type. 
     * Give it a name that you would recognise (recommended: your bot's name)
     * Paste your server link in the `URL/IP` field. 
     * Set the monitoring interval to 29 Minutes (bot will go down in 30 minutes inactivity)
     * Select yourself as one of the `Alert Contacts To Notify` so you're notified if the bot's offline.
3. Click on `Create Monitor` and the bot will be up 24/7!

## Note
Repl might not be able to host it 24/7 so it **will** have a downtime of few minutes in every 24 hours but the bot will stay online for as long as it can.