See all Methods for `discord-yt-poster`:

# 🧾 **__Methods__ - Table of Content**
- [**YTP#setChannel()**](https://github.com/Tomato6966/discord-yt-poster/wiki/Methods#ytpsetchannel---response----go-up-)
- [**YTP#getChannel()**](https://github.com/Tomato6966/discord-yt-poster/wiki/Methods#ytpgetchannel---response----go-up-)
- [**YTP#getChannels4User()**](https://github.com/Tomato6966/discord-yt-poster/wiki/Methods#ytpgetchannels4user---response----go-up-)
- [**YTP#editChannel()**](https://github.com/Tomato6966/discord-yt-poster/wiki/Methods#ytpeditchannel---response----go-up-)
- [**YTP#deleteChannel()**](https://github.com/Tomato6966/discord-yt-poster/wiki/Methods#ytpdeletechannel---response----go-up-)
- [**YTP#getAllChannels()**](https://github.com/Tomato6966/discord-yt-poster/wiki/Methods#ytpgetallchannels---response----go-up-)
- [**YTP#deleteAllChannels()**](https://github.com/Tomato6966/discord-yt-poster/wiki/Methods#ytpdeleteallchannels---response----go-up-)
- [**YTP#getChannelInfo()**](https://github.com/Tomato6966/discord-yt-poster/wiki/Methods#ytpgetchannelinfo---response----go-up-)
- [**YTP#getLatestVideos()**](https://github.com/Tomato6966/discord-yt-poster/wiki/Methods#ytpgetlatestvideos---response----go-up-)

***

## **YTP#setChannel() `->`** [`Response`](https://github.com/Tomato6966/discord-yt-poster/wiki/Response-setChannel) `<->` [`^ GO UP ^`](https://github.com/Tomato6966/discord-yt-poster/wiki/Methods#methods---table-of-content)
```js
/** Set a new YTChannel to a Guild ID
 * @param {string} ChannelLink Youtube Channel Link, example: https://youtube.com/c/Tomato6966
 * @param {OBJECT|DiscordChannel} DiscordChannel DiscordChannel with ID && guild parameters
 * @param {OBJECT|DiscordUser} DiscordUser DiscordUser with ID parameter. who owns the Link
 * @param {string} Notification Notification Message | OPTIONAL | DEFAULT: uses the options
 * @param {Boolean} preventDuplicates Default: True
 * Returns
*/

YTP.setChannel(ChannelLink, DiscordChannel, DiscordUser, Notification = this.options.defaults.Notification, preventDuplicates = true)
```

***

## **YTP#getChannel() `->`** [`Response`](https://github.com/Tomato6966/discord-yt-poster/wiki/Response-getChannel) `<->` [`^ GO UP ^`](https://github.com/Tomato6966/discord-yt-poster/wiki/Methods#methods---table-of-content)
```js
/** Get YTChannel for LINK
 * @param {string} DiscordGuildID Discord Guild id
 * @param {string} ChannelLink Youtube Channel Link, example: https://youtube.com/c/Tomato6966
 */

YTP.getChannel(DiscordGuildID, ChannelLink)
```

***

## **YTP#getChannels4User() `->`** [`Response`](https://github.com/Tomato6966/discord-yt-poster/wiki/Response-getChannels4User) `<->` [`^ GO UP ^`](https://github.com/Tomato6966/discord-yt-poster/wiki/Methods#methods---table-of-content)
```js
/** Get YTChannels for User
 * @param {string} DiscordGuildID Discord Guild id
 * @param {OBJECT|DiscordUser} DiscordUser DiscordUser with ID parameter
 */

YTP.getChannels4User(DiscordGuildID, DiscordUser)
```

***

## **YTP#editChannel() `->`** [`Response`](https://github.com/Tomato6966/discord-yt-poster/wiki/Response-editChannel) `<->` [`^ GO UP ^`](https://github.com/Tomato6966/discord-yt-poster/wiki/Methods#methods---table-of-content)
```js
/** Edit a specific YTChannel in a Guild ID
 * @param {string} ChannelLink Youtube Channel Link, example: https://youtube.com/c/Tomato6966
 * @param {OBJECT|DiscordChannel} DiscordChannel DiscordChannel with ID && guild parameters
 * @param {OBJECT|DiscordUser} DiscordUser DiscordUser with ID parameter. who owns the Link
 * @param {string} Notification Notification Message | OPTIONAL | DEFAULT: uses the options
*/

YTP.editChannel(ChannelLink, DiscordChannel, DiscordUser, Notification = this.options.defaults.Notification)
```

***

## **YTP#deleteChannel() `->`** [`Response`](https://github.com/Tomato6966/discord-yt-poster/wiki/Response-deleteChannel) `<->` [`^ GO UP ^`](https://github.com/Tomato6966/discord-yt-poster/wiki/Methods#methods---table-of-content)
```js
/** Delete a specific YTChannel in a Guild
 * @param {string} DiscordGuildID Discord Guild id
 * @param {string} ChannelLink Youtube Channel Link, example: https://youtube.com/c/Tomato6966
 */

YTP.deleteChannel(DiscordGuildID, ChannelLink)
```

***

## **YTP#getAllChannels() `->`** [`Response`](https://github.com/Tomato6966/discord-yt-poster/wiki/Response-getAllChannels) `<->` [`^ GO UP ^`](https://github.com/Tomato6966/discord-yt-poster/wiki/Methods#methods---table-of-content)
```js
/** Gets all Channels of a Guild
 * @param {string} DiscordGuildID Discord Guild id
 */

YTP.getAllChannels(DiscordGuildID)
```

***

## **YTP#deleteAllChannels() `->`** [`Response`](https://github.com/Tomato6966/discord-yt-poster/wiki/Response-deleteAllChannels) `<->` [`^ GO UP ^`](https://github.com/Tomato6966/discord-yt-poster/wiki/Methods#methods---table-of-content)
```js
/** Delete all Channels in a GUild
 * @param {string} DiscordGuildID Discord Guild id
 */

YTP.deleteAllChannels(DiscordGuildID)
```

***

## **YTP#getChannelInfo() `->`** [`Response`](https://github.com/Tomato6966/discord-yt-poster/wiki/Response-getChannelInfo) `<->` [`^ GO UP ^`](https://github.com/Tomato6966/discord-yt-poster/wiki/Methods#methods---table-of-content)
```js
/** Get Channel Information about a LINK
 * @param {string} ChannelLink Youtube Channel Link, example: https://youtube.com/c/Tomato6966
 */

YTP.getChannelInfo(YOUTUBECHANNELLINK)
```

***

## **YTP#getLatestVideos() `->`** [`Response`](https://github.com/Tomato6966/discord-yt-poster/wiki/Response-getLatestVideos) `<->` [`^ GO UP ^`](https://github.com/Tomato6966/discord-yt-poster/wiki/Methods#methods---table-of-content)
```js
/** Get Videos of a LINK
 * @param {string} ChannelLink Youtube Channel Link, example: https://youtube.com/c/Tomato6966
 */

YTP.getLatestVideos(YOUTUBECHANNELLINK)
```