This page is to go over configuration values in the config.yml

### discord-server-id
This value is the ID of the server that you link your Minecraft server to. This value is a must. If you change this value after linking the plugin will not operate as intended.

### proxy-port
This value is the port that the plugin's internal proxy runs on. This value is here in-case you have other things running on the same default port, giving you the option to change it. Usually speaking you won't have to edit this.

### strict-verification
This value tells the server to start in strict-verification mode. If this value is set to true, the server will kick players that are not verified. They will not be permitted to join until they verify via your discord.

### discord-link
This value is a link to your discord server.

### verified-prefix
This value tells the server if it should format chat messages with verification prefixes. If this is set to true, verified players that allow it will have a check next to their name in chat.

### api-token
Due to the nature of how the API works, the only way to access your data is through an API token. This is also true for the server itself. When setting up, you initially set this. For now, there's no other way to reset this without purging your data from the database.