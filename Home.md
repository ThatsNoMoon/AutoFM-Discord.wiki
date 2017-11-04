# FAQ:


### How do I make a bot account?
1. Go to the [Discord developer applications](https://discordapp.com/developers/applications/me) page
2. Click the **New App** button
3. Choose a name for your bot, as well as an icon (optional)
4. Click the **Create App** button
5. Click the Create a Bot User button, and click **Yes, do it!** to confirm
6. Under **APP BOT USER**, click to reveal your token. Copy this token into the config.txt in your bot's folder on the `token:` line
You should have a newly created bot account, and AutoFM should be able to log into Discord with your bot account's token.


### How can I add my bot account to my server?
**You must have the `Manage Server` permission to add a bot.**

```https://discordapp.com/oauth2/authorize?&client_id=CLIENT_ID_HERE&scope=bot&permissions=0```

Replace `CLIENT_ID_HERE` with the **Client ID** from your bot's app page. Enter the link into your browser, and select a server to add your bot to!

Optionally, head to the [Discord Permissions Calculator](https://discordapi.com/permissions.html) to customize your permissions.


### How do I set up AutoFM?
Setting up AutoFM's config is fairly well explained in the config file itself, but to set up the bot itself:
1. Download the latest `AutoFM.zip` from the [releases](https://github.com/ThatsNoMoon/AutoFM-Discord/releases) page, **NOT the source zip**
2. Extract all the files inside into their own folder, like `User/Desktop/AutoFM`
3. Open the `example_config.txt`, and edit it to your liking. Most settings are optional, but you must input the bot token (which you can get by following the directions above). Rename the file to `config.txt` once you are done.
4. If you did not set a YouTube playlist or a livestream in the config file, you must use the `playlist.txt` file. On each line, add a link to a song you want to add to AutoFM's playlist.
5. Once you are done configuring AutoFM, double-click `startbot.bat` to start it!
Make sure to read the guides above if you need to create your bot account or add it to your server.