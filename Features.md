### Bot
As of writing this, the bot includes two primary commands. The setup command found in configuration, and a verification command.

With the verification command, you run ?verify <linking_code> in a channel once you've typed /link in-game (or were kicked if strict-verification is on), to fully integrate your Minecraft account with your discord account. If the code if valid, and pending, the bot will verify the user.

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

## Chat Verification
If the server has the setting on in their configuration, and a verified player has the preference on, their message will be pre-formatted to indicate their verification status. You can also hover over the arrow to view their discord tag.

Base Message:<br>
![](https://i.imgur.com/FEb1aGM.png)

Indicated Discord:<br>
![](https://i.imgur.com/T3VJj3u.png)