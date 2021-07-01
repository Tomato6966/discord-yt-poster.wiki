## ⬅️ [**GO Back**](https://github.com/Tomato6966/discord-yt-poster/wiki/Responses)

# Method: 
> ```js
> YTP.editChannel(ChannelLink, DiscordChannel, DiscordUser, Notification, preventDuplicates = true)
> ```

***

> *Returns:* **[Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) <{DB-ChannelData-[OBJECT](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)}>**

***

```js
{
    YTchannel: 'https://youtube.com/c/Tomato6966',
    DiscordGuild: '814525315367698442',
    DiscordChannel: '859790431645466624',
    DiscordUser: '442355791412854784',
    oldvid: 'dKOLavT1pJ0',
    alrsent: [ 'dKOLavT1pJ0' ],
    message: '<@{discorduser}> Posted: **{videotitle}**, as \`{videoauthorname}\`\n{videourl}',

    allChannels: [
        {
            YTchannel: 'https://youtube.com/c/Tomato6966',
            DiscordGuild: '814525315367698442',
            DiscordChannel: '859790431645466624',
            DiscordUser: '442355791412854784',
            oldvid: 'dKOLavT1pJ0',
            alrsent: [ 'dKOLavT1pJ0' ],
            message: '<@{discorduser}> Posted: **{videotitle}**, as \`{videoauthorname}\`\n{videourl}'
        }
    ],

    beforeEditChannel: {
            YTchannel: 'https://youtube.com/c/Tomato6966',
            DiscordGuild: '814525315367698442',
            DiscordChannel: '859790431645466624',
            DiscordUser: '442355791412854784',
            oldvid: 'dKOLavT1pJ0',
            alrsent: [ 'dKOLavT1pJ0' ],
            message: '<@{discorduser}> Posted: **{videotitle}**, as \`{videoauthorname}\`\n{videourl}'
    }
}    
```