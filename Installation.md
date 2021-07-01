# **Installation** 
```sh
npm install discord-yt-poster@latest
```
IT IS IMPORTANT, to add that it once the BOT IS ONLINE!
```js
const YoutubePoster = require("discord-yt-poster");
//Suggesting to require it once the bot is online, to reduce bugs...
client.on("ready", () => client.YTP = new YoutubePoster(client));
//use the methods
client.YTP.<Method>(<Options>); //returns -> Promise -> <OBJECT/ARRAY -- CHANNEL DATA>
//The logging is the package doing for you, you just need to use the setChannel() function in order to set the first channel which should get listened to!
```

## 📫 **Join our [Discord Server](https://discord.gg/FQGXbypRf8) for Support**

***

## ❓ **See the possible [Options](https://github.com/Tomato6966/discord-yt-poster/wiki/Options) when creating a YoutubePoster Class**
