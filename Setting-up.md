### Setting up!
・Get your bot token!  
・Copy the token and fill in the information needed into the `config.json` file.  
・Replace all the information according to the variables needed in the file.  

``` 
{
    "token": "insert-your-bot-token-here",
    "owners": "owner-id-only",
    "logging": "logging-channel-for-server-joins",
    "server": "insert-your-main-server-id",
    "prefix": ";",
    "activity": "games!"
}
```
**Change the variables with proper values**, with the token with the bot's token, owner id (make sure that there's only 1 id), a text channel to log server joins/leaves, and change the prefix and activity (the one that would appear on the bot's status) if you ever need to. Make sure that you put in your server id (an integer) so that the bot will listen to commands.