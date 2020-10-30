### Bot
As of writing this, the bot includes two primary commands. The setup command found in configuration, and a verification command.

With the verification command, you run ?verify <linking_code> in a channel once you've typed /link in-game (or were kicked if strict-verification is on), to fully integrate your Minecraft account with your discord account. If the code is valid, and pending, the bot will verify the user.

### Plugin

## /link
This command / feature runs in a two fold system.

The first system, is a loose verification system in which a player is permitted to login regardless of their linking status. They receive a verification code by typing /link. This is the message they'll receive a message:
![](https://i.imgur.com/BogSZgv.png)

The second system, is a strict verification in which a player is forced to verify before they are allowed to join the server. If they aren't verified they will be kicked with the message:
![](https://i.imgur.com/6uOt9WF.png)

## /prefs
This command is designed to allow players to toggle features they don't want. The player simply types /prefs, clicks the block to switch the on / off state of the preference, then clicks the arrow to save their preferences.

![](https://i.imgur.com/mhVV1q1.png)

## /status
This command is designed to allow players to check the discord status of in-game players. As long as the target player is online, and have the preference toggled to on, this command will work. Players can also check their own status simply by leaving the argument out.

![](https://cdn.discordapp.com/attachments/533373910696329236/771720091435270154/2020-10-30_08.59.35.png)
![](https://cdn.discordapp.com/attachments/533373910696329236/771718915066691584/2020-10-30_08.54.51.png)
![](https://cdn.discordapp.com/attachments/533373910696329236/771720099932799006/2020-10-30_08.59.38.png)

## Chat Verification
If the server has the setting on in their configuration, and a verified player has the preference on, their message will be pre-formatted to indicate their verification status. You can also hover over the arrow to view their discord tag.

Base Message:<br>
![](https://i.imgur.com/FEb1aGM.png)

Indicated Discord:<br>
![](https://i.imgur.com/T3VJj3u.png)

