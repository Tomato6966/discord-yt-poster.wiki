`~~# **This is powered by the Database module, which we use!**~~`

`~~# Credits too: [JOSH](https://josh.evie.dev/)~~`

`~~# > [Click here to see the Providers information](https://josh.evie.dev/providers/about)~~`


`~~# JSON, provider | DEFAULT (not needed to define it, but you can~~`
````js`
`const YoutubePoster = require("discord-yt-poster");`
`//Create a Client with OPTIONS`
`client.on("ready", () => {`
  `const options = {`
            `loop_delays_in_min: 5, //don't go under 0!`
            `defaults: {`
                `Notification: "<@{discorduser}> Posted: **{videotitle}**, as \`{videoauthorname}\`\n{videourl}"`
            `},`
            `provider: JoshJSON, `
            `providerOptions: {},`
        `};`
  `client.YTP = new YoutubePoster(client, options)`
`});`
`````

`# MongoDb, provider`
`> `npm i @joshdb/core @joshdb/mongo``
````js`
`const YoutubePoster = require("discord-yt-poster");`
`const JoshMongo = require("@joshdb/mongo");`
`//Create a Client with OPTIONS`
`client.on("ready", () => {`
  `const options = {`
            `loop_delays_in_min: 5, //don't go under 0!`
            `defaults: {`
                `Notification: "<@{discorduser}> Posted: **{videotitle}**, as \`{videoauthorname}\`\n{videourl}"`
            `},`
            `provider: JoshMongo, `
            `providerOptions: {`
               `collection: "YoutubePoster",`
               `url: 'mongodb://localhost'`
            `},`
        `};`
  `client.YTP = new YoutubePoster(client, options)`
`});`
`````

`# SQLITE, provider`
`> `npm i @joshdb/sqlite``
````js`
`const YoutubePoster = require("discord-yt-poster");`
`const JoshSqlite = require("@joshdb/sqlite");`
`//Create a Client with OPTIONS`
`client.on("ready", () => {`
  `const options = {`
            `loop_delays_in_min: 5, //don't go under 0!`
            `defaults: {`
                `Notification: "<@{discorduser}> Posted: **{videotitle}**, as \`{videoauthorname}\`\n{videourl}"`
            `},`
            `provider: JoshSqlite, `
        `};`
  `client.YTP = new YoutubePoster(client, options)`
`});`
`````

`# IndexedDb, provider`
`> `npm i @joshdb/indexeddb``
````js`
`const YoutubePoster = require("discord-yt-poster");`
`const JoshIndexeddb = require("@joshdb/indexeddb");`
`//Create a Client with OPTIONS`
`client.on("ready", () => {`
  `const options = {`
            `loop_delays_in_min: 5, //don't go under 0!`
            `defaults: {`
                `Notification: "<@{discorduser}> Posted: **{videotitle}**, as \`{videoauthorname}\`\n{videourl}"`
            `},`
            `provider: JoshIndexeddb, `
        `};`
  `client.YTP = new YoutubePoster(client, options)`
`});`
`````