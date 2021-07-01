# Not that this is just, a VERY SIMPLE EXAMPLE, you can see a More "Advanced" Example [HERE](https://github.com/Tomato6966/discord-yt-poster/wiki/example-with-all-commands)!
> [**Join my Discord Server for help**](https://discord.gg/FQGXbypRf8)

```js
//require the Module
const YoutubePoster = require("discord-yt-poster");
//require discord.js
const Discord = require("discord.js");
//Create the Bot
const client = new Discord.Client();
//define a PREFIX
const prefix = "!";

//Read Event 
client.on("ready", () => {
    console.log(`${client.user.tag} is online and ready 2 be used!`); // eslint-disable-line no-console
    //Set the Client.YTP after the Bot is online!
    client.YTP = new YoutubePoster(client);
});


//Log Message
client.on("message", async (message) => {
    //if in a dm or msg from a bot, return 
    if (!message.guild || message.author.bot) return; 

    const args = message.content.slice(prefix.length).trim().split(" ");
    const cmd = args.shift().toLowerCase();

    let toreplace_format =  
        `**\`{videourl}\` ==> URL / LINK**` + "\n" +
        `**\`{videotitle}\` ==> TITLE / NAME**` + "\n" +
        `**\`{videoauthorname}\` ==> Channelauthor NAME**` + "\n" +
        `**\`{discorduser}\` ==> ID of the LINKED USER**`;

    if (cmd === "set" || cmd === "add" || cmd === "youtube") {
        let ChannelLink = args[0];
        let DiscordChannel = message.mentions.channels.filter(c => c.guild.id == message.guild.id).first() || message.guild.channels.cache.get(args[1]);
        let DiscordUser = message.mentions.members.filter(m => m.guild.id == message.guild.id).first()?.user || message.guild.members.cache.get(args[2])?.user;
        let Notification = args.slice(3).join(" ") || client.YTP.options.defaults.Notification;
        let preventDuplicates = true;
        //if invalid format send error
        if(!ChannelLink || !DiscordChannel || !DiscordUser) return message.reply(`:x: Usage: \`${prefix}set <LINK> <CHANNEL> <USER> [TEXT...]\`\n\n**Replacements:**\n` + toreplace_format + `**__DEFAULT MESSAGE:__** \`\`\`${client.YTP.options.defaults.Notification}\`\`\``)
        //set the new Channel
        client.YTP.setChannel(ChannelLink, DiscordChannel, DiscordUser, Notification, preventDuplicates = true)
        .then(ch =>{
            //console.log(ch)
            message.reply(`I will now post Notifications for ${ch.YTchannel} (<@${ch.DiscordUser}>) in <#${ch.DiscordChannel}>\n\nThe Message:\n${ch.message}`).then(msg=>msg.react("👍"))
        }).catch(e=>{
            console.log(e);
            message.reply(`${e.message ? e.message : e}`, {code: "js"})
        })
    }

    if (cmd === "remove" || cmd === "delete" || cmd == "del") {
        let ChannelLink = args[0];
        if(!ChannelLink) return message.reply(`:x: Usage: \`${prefix}del <LINK>`)
        //delete the Channel
        client.YTP.deleteChannel(message.guild.id, ChannelLink)
        .then(ch =>{
            //console.log(ch)
            message.reply(`I deleted the Settings for ${ch.YTchannel} (<@${ch.DiscordUser}>), posting in <#${ch.DiscordChannel}>\n\nThe Message:\n${ch.message}`).then(msg=>msg.react("👍"))
        }).catch(e=>{
            console.log(e);
            message.reply(`${e.message ? e.message : e}`, {code: "js"})
        })
    }
});

//login to the Discord Bot
client.login("PASTE YOUR TOKEN")
```