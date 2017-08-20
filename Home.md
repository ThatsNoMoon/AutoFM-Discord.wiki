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
Replace `CLIENT_ID_HERE` with the **Client ID** from your bot's app page. Enter the link into your browser, and select a server!