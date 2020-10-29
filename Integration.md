### Overview
I've designed the configuration to be as simple as possible. All you need to do is simply verify your ownership of the Minecraft server through a few simple steps.

### Configuring the plugin for base integration
The first thing you're going to want to do is configure your plugin to contain the data it needs for integration. 

Before we start, you're going to want your discord server's id and a randomly generated token.

If you're not sure on how to get your servers id please visit [https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-](this) link. 

As for a token, you can go to [https://randomkeygen.com/](here) and select one you deem fit.

For the sake of this tutorial, I'm going to pre-define my values for use in the next steps.
My id will be: 1223123123
My token will be: 0SYjzsLg5XIQywUyLLVUNgf6t39rhxWw


Now that you have these two values, we can move on to configuring your server.
When you open your config.yml you may see a lot of confusing values, but for the sake of integrating your discord server, the only two important ones are:
```yml
discord-server-id: 1223123123
api-token: 0SYjzsLg5XIQywUyLLVUNgf6t39rhxWw
```

All you need to do is simply insert the values you grabbed earlier into their corresponding fields, and restart the server.

### Linking your servers
Now that you've configured the plugin to know the server id, go to the server you got the ID from. Make sure you have your token from earlier on hand, alongside your server's IP and the `proxy-port` value in your configuration file.

All that you have to do now is run the setup command.
?setup <ip:port> <token>

Let's say my server's ip was 127.0.0.1, with the configuration I did earlier, I would run:
`?setup 127.0.0.1:8080 0SYjzsLg5XIQywUyLLVUNgf6t39rhxWw`

The bot will then respond with a success or error message. The messages are designed to be intuitive, so if there's an error, you can usually fix it with ease. If the bot responds with this

![](https://i.imgur.com/hIlImA8.png)

message, you're good to go. Your servers are now integrated.