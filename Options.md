```js
const YoutubePoster = require("discord-yt-poster");
//Create a Client with OPTIONS
client.on("ready", () => {
  const options = {
            loop_delays_in_min: 5, //don't go under 0!
            defaults: {
                Notification: "<@{discorduser}> Posted: **{videotitle}**, as \`{videoauthorname}\`\n{videourl}"
            },
            //provider: JoshJSON, 
            //providerOptions: {},
        };
  client.YTP = new YoutubePoster(client, options)
});
```

# Example, **how to use a Mongoose Database** Provider
> `npm i @joshdb/core @joshdb/mongo`
```js
const YoutubePoster = require("discord-yt-poster");
const JoshMongo = require("@joshdb/mongo");
//Create a Client with OPTIONS
client.on("ready", () => {
  const options = {
            loop_delays_in_min: 5, //don't go under 0!
            defaults: {
                Notification: "<@{discorduser}> Posted: **{videotitle}**, as \`{videoauthorname}\`\n{videourl}"
            },
            provider: JoshMongo, 
            providerOptions: {
               url: 'mongodb://localhost'
            },
        };
  client.YTP = new YoutubePoster(client, options)
});
```

# See the [other Database Provider Options](https://github.com/Tomato6966/discord-yt-poster/wiki/Databases)