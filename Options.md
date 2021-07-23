```js
const YoutubePoster = require("discord-yt-poster");
//Create a Client with OPTIONS
client.on("ready", () => {
  const options = {
            loop_delays_in_min: 5, //don't go under 0!
            defaults: {
                Notification: "<@{discorduser}> Posted: **{videotitle}**, as \`{videoauthorname}\`\n{videourl}"
            },
        };
  client.YTP = new YoutubePoster(client, options)
});
```