## Classes

<dl>
<dt><a href="#MultipartStream">MultipartStream</a></dt>
<dd></dd>
<dt><a href="#TelegramBot">TelegramBot</a></dt>
<dd></dd>
</dl>

<a name="MultipartStream"></a>

## MultipartStream
**Kind**: global class  
<a name="new_MultipartStream_new"></a>

### new MultipartStream(name, source)
Object to wrap file uploads to Telegram via `multipart/form-data`.
The input can be a `Stream` for binary reading or a `Path` to the file.


| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | the name of the file |
| source | <code>io.Stream</code> \| <code>fs.Path</code> | input binary stream or a path to the file |

<a name="TelegramBot"></a>

## TelegramBot
**Kind**: global class  

* [TelegramBot](#TelegramBot)
    * [new TelegramBot(token)](#new_TelegramBot_new)
    * [.setWebhook(url, cert)](#TelegramBot+setWebhook)
    * [.getUpdates(options)](#TelegramBot+getUpdates)
    * [.getMe()](#TelegramBot+getMe)
    * [.sendMessage(chatId, text, options)](#TelegramBot+sendMessage)
    * [.answerInlineQuery(inlineQueryId, results, options)](#TelegramBot+answerInlineQuery)
    * [.forwardMessage(chatId, fromChatId, messageId, options)](#TelegramBot+forwardMessage)
    * [.sendPhoto(chatId, photo, options)](#TelegramBot+sendPhoto)
    * [.sendAudio(chatId, audio, options)](#TelegramBot+sendAudio)
    * [.sendDocument(chatId, document, options)](#TelegramBot+sendDocument)
    * [.sendSticker(chatId, sticker, options)](#TelegramBot+sendSticker)
    * [.sendVideo(chatId, video, options)](#TelegramBot+sendVideo)
    * [.sendVideoNote(chatId, videoNote, options)](#TelegramBot+sendVideoNote)
    * [.sendVoice(chatId, voice, options)](#TelegramBot+sendVoice)
    * [.sendLocation(chatId, latitude, longitude, options)](#TelegramBot+sendLocation)
    * [.sendVenue(chatId, latitude, longitude, title, address, options)](#TelegramBot+sendVenue)
    * [.sendContact(chatId, phoneNumber, firstName, options)](#TelegramBot+sendContact)
    * [.sendChatAction(chatId, action)](#TelegramBot+sendChatAction)
    * [.getUserProfilePhotos(userId, options)](#TelegramBot+getUserProfilePhotos)
    * [.getFile(fileId)](#TelegramBot+getFile)
    * [.kickChatMember(chatId, userId)](#TelegramBot+kickChatMember)
    * [.leaveChat(chatId)](#TelegramBot+leaveChat)
    * [.unbanChatMember(chatId, userId)](#TelegramBot+unbanChatMember)
    * [.getChat(chatId)](#TelegramBot+getChat)
    * [.getChatAdministrators(chatId)](#TelegramBot+getChatAdministrators)
    * [.getChatMembersCount(chatId)](#TelegramBot+getChatMembersCount)
    * [.getChatMember(chatId, userId)](#TelegramBot+getChatMember)
    * [.answerCallbackQuery(callbackQueryId, options)](#TelegramBot+answerCallbackQuery)
    * [.editMessageText(text, options)](#TelegramBot+editMessageText)
    * [.editMessageCaption(options)](#TelegramBot+editMessageCaption)
    * [.editMessageReplyMarkup(options)](#TelegramBot+editMessageReplyMarkup)
    * [.getWebhookInfo()](#TelegramBot+getWebhookInfo)
    * [.deleteMessage(chatId, messageId)](#TelegramBot+deleteMessage)
    * [.restrictChatMember(chatId, userId, options)](#TelegramBot+restrictChatMember)
    * [.promoteChatMember(chatId, userId, options)](#TelegramBot+promoteChatMember)
    * [.exportChatInviteLink(chatId)](#TelegramBot+exportChatInviteLink)
    * [.setChatPhoto(chatId, photo)](#TelegramBot+setChatPhoto)
    * [.deleteChatPhoto(chatId)](#TelegramBot+deleteChatPhoto)
    * [.setChatTitle(chatId, title)](#TelegramBot+setChatTitle)
    * [.setChatDescription(chatId, description)](#TelegramBot+setChatDescription)
    * [.pinChatMessage(chatId, messageId, options)](#TelegramBot+pinChatMessage)
    * [.unpinChatMessage(chatId)](#TelegramBot+unpinChatMessage)
    * [.getStickerSet(name)](#TelegramBot+getStickerSet)
    * [.uploadStickerFile(userId, pngSticker)](#TelegramBot+uploadStickerFile)
    * [.createNewStickerSet(userId, name, title, pngSticker, emojis, options)](#TelegramBot+createNewStickerSet)
    * [.addStickerToSet(userId, name, title, pngSticker, emojis, options)](#TelegramBot+addStickerToSet)
    * [.setStickerPositionInSet(sticker, position)](#TelegramBot+setStickerPositionInSet)
    * [.deleteStickerFromSet(sticker)](#TelegramBot+deleteStickerFromSet)

<a name="new_TelegramBot_new"></a>

### new TelegramBot(token)
A Telegram Bot API client. It manages the HTTPS-based communication with the API endpoint.


| Param | Type | Description |
| --- | --- | --- |
| token | <code>string</code> | the bot's unique authentication token |

<a name="TelegramBot+setWebhook"></a>

### telegramBot.setWebhook(url, cert)
Registers a webhook for the bot. The provided URL must be using HTTPS for secure communication.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#setwebhook">Telegram Bot API - setWebhook</a>  

| Param | Type | Description |
| --- | --- | --- |
| url | <code>string</code> | the bot's HTTPS callback URL. An empty string removes the webhook. |
| cert | [<code>MultipartStream</code>](#MultipartStream) | optional self-signed public key certificate |

<a name="TelegramBot+getUpdates"></a>

### telegramBot.getUpdates(options)
Retrieves updates using long polling requests.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#getupdates">Telegram Bot API - getUpdates</a>  

| Param | Type | Description |
| --- | --- | --- |
| options | <code>Object</code> | optional parameters |

<a name="TelegramBot+getMe"></a>

### telegramBot.getMe()
Test method to verify the auth token is working. Returns basic information about the bot.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#getme">Telegram Bot API - getMe</a>  
<a name="TelegramBot+sendMessage"></a>

### telegramBot.sendMessage(chatId, text, options)
Sends a text message. On success, the sent message is returned.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#sendmessage">Telegram Bot API - sendMessage</a>  

| Param | Type | Description |
| --- | --- | --- |
| chatId | <code>number</code> \| <code>string</code> | identifier for the target chat |
| text | <code>string</code> | message text |
| options | <code>Object</code> | optional parameters |

<a name="TelegramBot+answerInlineQuery"></a>

### telegramBot.answerInlineQuery(inlineQueryId, results, options)
Answers inline queries for inline-enabled bots. No more than 50 results per query are allowed.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#answerinlinequery">Telegram Bot API - answerInlineQuery</a>  

| Param | Type | Description |
| --- | --- | --- |
| inlineQueryId | <code>numer</code> \| <code>string</code> | the query id |
| results | <code>Array</code> | array of `InlineQueryResult` objects |
| options | <code>Object</code> | optional parameters |

**Example**  
```js
updates.forEach(function(update) {
  if (utils.isInlineQuery(update)) {
    let query = utils.getInlineQuery(update);

    let searchResults = [
      {
        "type": "article",
        "id": "http://orf.at/stories/2353452/2353453/",
        "url": "http://orf.at/stories/2353452/2353453/",
        "title": "Noch mehr grünes Wasser",
        "description": "Jetzt sind beide Becken grün.",
        "thumb_url": "http://orf.at/static/4705004.jpg",
        "thumb_width": 640,
        "thumb_height": 360,
        "input_message_content": {
          "message_text": "Oje, noch mehr grünes Wasser!"
        }
      }
    ];

    bot.answerInlineQuery(query.id, searchResults, {
      cache_time: 5
    });
  }
});
```
<a name="TelegramBot+forwardMessage"></a>

### telegramBot.forwardMessage(chatId, fromChatId, messageId, options)
Forwards messages of any kind to another chat.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#forwardmessage">Telegram Bot API - forwardMessage</a>  

| Param | Type | Description |
| --- | --- | --- |
| chatId | <code>number</code> \| <code>string</code> | target chat id |
| fromChatId | <code>number</code> \| <code>string</code> | source chat id |
| messageId | <code>number</code> \| <code>string</code> | message id from the source chat |
| options | <code>Object</code> | optional parameters |

<a name="TelegramBot+sendPhoto"></a>

### telegramBot.sendPhoto(chatId, photo, options)
Sends a photo to a chat.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#sendphoto">Telegram Bot API - sendPhoto</a>  

| Param | Type | Description |
| --- | --- | --- |
| chatId | <code>number</code> \| <code>string</code> | target chat id |
| photo | [<code>MultipartStream</code>](#MultipartStream) | multipart photo object |
| options | <code>Object</code> | optional parameters |

<a name="TelegramBot+sendAudio"></a>

### telegramBot.sendAudio(chatId, audio, options)
Sends an audio message to a chat.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#sendaudio">Telegram Bot API - sendAudio</a>  

| Param | Type | Description |
| --- | --- | --- |
| chatId | <code>number</code> \| <code>string</code> | target chat id |
| audio | [<code>MultipartStream</code>](#MultipartStream) | multipart audio object |
| options | <code>Object</code> | optional parameters |

<a name="TelegramBot+sendDocument"></a>

### telegramBot.sendDocument(chatId, document, options)
Sends a document to a chat.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#senddocument">Telegram Bot API - sendDocument</a>  

| Param | Type | Description |
| --- | --- | --- |
| chatId | <code>number</code> \| <code>string</code> | target chat id |
| document | [<code>MultipartStream</code>](#MultipartStream) | multipart document object |
| options | <code>Object</code> | optional parameters |

<a name="TelegramBot+sendSticker"></a>

### telegramBot.sendSticker(chatId, sticker, options)
Sends a `.webp` sticker to a chat.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#sendsticker">Telegram Bot API - sendSticker</a>  

| Param | Type | Description |
| --- | --- | --- |
| chatId | <code>number</code> \| <code>string</code> | target chat id |
| sticker | [<code>MultipartStream</code>](#MultipartStream) | multipart sticker object |
| options | <code>Object</code> | optional parameters |

<a name="TelegramBot+sendVideo"></a>

### telegramBot.sendVideo(chatId, video, options)
Sends a `mp4` video to the chat.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#sendvideo">Telegram Bot API - sendVideo</a>  

| Param | Type | Description |
| --- | --- | --- |
| chatId | <code>number</code> \| <code>string</code> | target chat id |
| video | [<code>MultipartStream</code>](#MultipartStream) | multipart video object |
| options | <code>Object</code> | optional parameters |

<a name="TelegramBot+sendVideoNote"></a>

### telegramBot.sendVideoNote(chatId, videoNote, options)
Sends a `mp4` video note of up to 1 minute long to the chat.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#sendvideonote">Telegram Bot API - sendVideoNote</a>  

| Param | Type | Description |
| --- | --- | --- |
| chatId | <code>number</code> \| <code>string</code> | target chat id |
| videoNote | [<code>MultipartStream</code>](#MultipartStream) | multipart video object |
| options | <code>Object</code> | optional parameters |

<a name="TelegramBot+sendVoice"></a>

### telegramBot.sendVoice(chatId, voice, options)
Sends a voice message encoded with ogg and the low-latency Opus lossy audio coding format.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#sendvoice">Telegram Bot API - sendVoice</a>  

| Param | Type | Description |
| --- | --- | --- |
| chatId | <code>number</code> \| <code>string</code> | target chat id |
| voice | [<code>MultipartStream</code>](#MultipartStream) | multipart voice recording object |
| options | <code>Object</code> | optional parameters |

<a name="TelegramBot+sendLocation"></a>

### telegramBot.sendLocation(chatId, latitude, longitude, options)
Sends a point on a map.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#sendlocation">Telegram Bot API - sendLocation</a>  

| Param | Type | Description |
| --- | --- | --- |
| chatId | <code>number</code> \| <code>string</code> | target chat id |
| latitude | <code>number</code> | numeric latitude |
| longitude | <code>number</code> | numeric longitude |
| options | <code>Object</code> | optional parameters |

<a name="TelegramBot+sendVenue"></a>

### telegramBot.sendVenue(chatId, latitude, longitude, title, address, options)
Sends detailed information about a venue.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#sendvenue">Telegram Bot API - sendVenue</a>  

| Param | Type | Description |
| --- | --- | --- |
| chatId | <code>number</code> \| <code>string</code> | target chat id |
| latitude | <code>number</code> | numeric latitude |
| longitude | <code>number</code> | numeric longitude |
| title | <code>string</code> | venue name or title |
| address | <code>string</code> | detailed address of the venue |
| options | <code>Object</code> | optional parameters |

<a name="TelegramBot+sendContact"></a>

### telegramBot.sendContact(chatId, phoneNumber, firstName, options)
Sends a contact. The optional `last_name` has to be sent in the additional parameters.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#sendcontact">Telegram Bot API - sendContact</a>  

| Param | Type | Description |
| --- | --- | --- |
| chatId | <code>number</code> \| <code>string</code> | target chat id |
| phoneNumber | <code>string</code> | phone number as string |
| firstName | <code>string</code> | contact's first name |
| options | <code>Object</code> | optional parameters |

<a name="TelegramBot+sendChatAction"></a>

### telegramBot.sendChatAction(chatId, action)
Sends a work in progress indicator to the user. This might be useful if the bot needs more time
to answer a specific message by the user.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#sendchataction">Telegram Bot API - sendChatAction</a>  

| Param | Type | Description |
| --- | --- | --- |
| chatId | <code>number</code> \| <code>string</code> | target chat id |
| action | <code>string</code> | type of action or response a user will see in the future |

<a name="TelegramBot+getUserProfilePhotos"></a>

### telegramBot.getUserProfilePhotos(userId, options)
Retrieves a list of profile pictures for a user.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#getuserprofilephotos">Telegram Bot API - getUserProfilePhotos</a>  

| Param | Type | Description |
| --- | --- | --- |
| userId | <code>number</code> \| <code>string</code> | user identifier |
| options | <code>Object</code> | optional parameters |

<a name="TelegramBot+getFile"></a>

### telegramBot.getFile(fileId)
Retrieves basic information about the requested file and prepares it for downloading.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#getfile">Telegram Bot API - getFile</a>  

| Param | Type |
| --- | --- |
| fileId | <code>string</code> | 

<a name="TelegramBot+kickChatMember"></a>

### telegramBot.kickChatMember(chatId, userId)
Kicks a user from a group or a supergroup.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#kickchatmember">Telegram Bot API - kickChatMember</a>  

| Param | Type | Description |
| --- | --- | --- |
| chatId | <code>number</code> \| <code>string</code> | target chat id |
| userId | <code>number</code> \| <code>string</code> | user to kick |

<a name="TelegramBot+leaveChat"></a>

### telegramBot.leaveChat(chatId)
Lets a bot leave a group, supergroup or channel. The method returns `true` on success.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#leavechat">Telegram Bot API - leaveChat</a>  

| Param | Type | Description |
| --- | --- | --- |
| chatId | <code>number</code> \| <code>string</code> | target chat id |

<a name="TelegramBot+unbanChatMember"></a>

### telegramBot.unbanChatMember(chatId, userId)
Annuls a ban of a chat member for the given supergroup. The user must join again via a link or invite.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#unbanchatmember">Telegram Bot API - unbanChatMember</a>  

| Param | Type | Description |
| --- | --- | --- |
| chatId | <code>number</code> \| <code>string</code> | the target chat id |
| userId | <code>number</code> \| <code>string</code> | user to unban |

<a name="TelegramBot+getChat"></a>

### telegramBot.getChat(chatId)
Retrieves detailed information about the given chat

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#getchat">Telegram Bot API - getChat</a>  

| Param | Type | Description |
| --- | --- | --- |
| chatId | <code>number</code> \| <code>string</code> | target chat or username of the target supergroup or channel (in the format `@channelusername`) |

<a name="TelegramBot+getChatAdministrators"></a>

### telegramBot.getChatAdministrators(chatId)
Retrieves an array with a list of administrators in a chat.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#getchatadministrators">Telegram Bot API - getChatAdministrators</a>  

| Param | Type | Description |
| --- | --- | --- |
| chatId | <code>number</code> \| <code>string</code> | target chat id |

<a name="TelegramBot+getChatMembersCount"></a>

### telegramBot.getChatMembersCount(chatId)
Returns an integer number of members in a chat.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#getchatmemberscount">Telegram Bot API - getChatMembersCount</a>  

| Param | Type | Description |
| --- | --- | --- |
| chatId | <code>number</code> \| <code>string</code> | target chat id |

<a name="TelegramBot+getChatMember"></a>

### telegramBot.getChatMember(chatId, userId)
Retrieves information about a member of a chat.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#getchatmember">Telegram Bot API - getChatMember</a>  

| Param | Type | Description |
| --- | --- | --- |
| chatId | <code>number</code> \| <code>string</code> | target chat id |
| userId | <code>number</code> \| <code>string</code> | user identifier |

<a name="TelegramBot+answerCallbackQuery"></a>

### telegramBot.answerCallbackQuery(callbackQueryId, options)
Sends answers to callback queries sent from inline keyboards.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#answercallbackquery">Telegram Bot API - answerCallbackQuery</a>  

| Param | Type | Description |
| --- | --- | --- |
| callbackQueryId | <code>number</code> \| <code>string</code> | unique callback query identifier to answer to |
| options | <code>Object</code> | optional parameters |

<a name="TelegramBot+editMessageText"></a>

### telegramBot.editMessageText(text, options)
Edits text messages sent by the bot or via the bot in inline queries.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#editmessagetext">Telegram Bot API - editMessageText</a>  

| Param | Type | Description |
| --- | --- | --- |
| text | <code>string</code> | the new text |
| options | <code>Object</code> | optional parameters depending on the type of message to update |

<a name="TelegramBot+editMessageCaption"></a>

### telegramBot.editMessageCaption(options)
Edits captions of messages sent by the bot or via the bot for inline bots.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#editmessagecaption">Telegram Bot API - editMessageCaption</a>  

| Param | Type | Description |
| --- | --- | --- |
| options | <code>Object</code> | optional parameters depending on the type of message to update |

<a name="TelegramBot+editMessageReplyMarkup"></a>

### telegramBot.editMessageReplyMarkup(options)
Edits only the reply markup of messages sent by the bot or via the bot for inline bots.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#editmessagereplymarkup">Telegram Bot API - editMessageReplyMarkup</a>  

| Param | Type | Description |
| --- | --- | --- |
| options | <code>Object</code> | optional parameters depending on the type of message to update |

<a name="TelegramBot+getWebhookInfo"></a>

### telegramBot.getWebhookInfo()
Returns information about the current webhook configuration.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#getwebhookinfo">Telegram Bot API - getWebhookInfo</a>  
<a name="TelegramBot+deleteMessage"></a>

### telegramBot.deleteMessage(chatId, messageId)
Deletes a message after being sent.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#deletemessage">Telegram Bot API - deleteMessage</a>  

| Param | Type | Description |
| --- | --- | --- |
| chatId | <code>number</code> \| <code>string</code> | identifier for the target chat |
| messageId | <code>number</code> \| <code>string</code> | identifier for the message to delete |

<a name="TelegramBot+restrictChatMember"></a>

### telegramBot.restrictChatMember(chatId, userId, options)
Restricts a user in a supergroup. The bot must be an administrator in the supergroup for this to work.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#restrictchatmember">Telegram Bot API - restrictChatMember</a>  

| Param | Type | Description |
| --- | --- | --- |
| chatId | <code>number</code> \| <code>string</code> | target chat id |
| userId | <code>number</code> | identifier of the target user |
| options | <code>object</code> | optional parameters |

<a name="TelegramBot+promoteChatMember"></a>

### telegramBot.promoteChatMember(chatId, userId, options)
Use this method to promote or demote a user in a supergroup or a channel.
The bot must be an administrator in the supergroup or channel for this to work.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#promotechatmember">Telegram Bot API - promoteChatMember</a>  

| Param | Type | Description |
| --- | --- | --- |
| chatId | <code>number</code> \| <code>string</code> | target chat id |
| userId | <code>number</code> | identifier of the target user |
| options | <code>object</code> | optional parameters |

<a name="TelegramBot+exportChatInviteLink"></a>

### telegramBot.exportChatInviteLink(chatId)
Exports an invite link to a supergroup or a channel.
The bot must be an administrator in the supergroup or channel for this to work.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#exportchatinvitelink">Telegram Bot API - exportChatInviteLink</a>  

| Param | Type | Description |
| --- | --- | --- |
| chatId | <code>number</code> \| <code>string</code> | target chat id |

<a name="TelegramBot+setChatPhoto"></a>

### telegramBot.setChatPhoto(chatId, photo)
Sets the profile photo of a chat.
The bot must be an administrator in the supergroup or channel for this to work.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#setchatphoto">Telegram Bot API - setChatPhoto</a>  

| Param | Type | Description |
| --- | --- | --- |
| chatId | <code>number</code> \| <code>string</code> | target chat id |
| photo | [<code>MultipartStream</code>](#MultipartStream) | multipart photo object |

<a name="TelegramBot+deleteChatPhoto"></a>

### telegramBot.deleteChatPhoto(chatId)
Deletes a profile photo in a chat.
The bot must be an administrator in the supergroup or channel for this to work.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#deletechatphoto">Telegram Bot API - deleteChatPhoto</a>  

| Param | Type | Description |
| --- | --- | --- |
| chatId | <code>number</code> \| <code>string</code> | target chat id |

<a name="TelegramBot+setChatTitle"></a>

### telegramBot.setChatTitle(chatId, title)
Changes the title of a chat.
The bot must be an administrator in the supergroup or channel for this to work.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#setchattitle">Telegram Bot API - setChatTitle</a>  

| Param | Type | Description |
| --- | --- | --- |
| chatId | <code>number</code> \| <code>string</code> | target chat id |
| title | <code>string</code> | the new title, between 1 and 255 characters |

<a name="TelegramBot+setChatDescription"></a>

### telegramBot.setChatDescription(chatId, description)
Changes the description of a chat.
The bot must be an administrator in the supergroup or channel for this to work.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#setchatdescription">Telegram Bot API - setChatDescription</a>  

| Param | Type | Description |
| --- | --- | --- |
| chatId | <code>number</code> \| <code>string</code> | target chat id |
| description | <code>string</code> | the new description, between 1 and 255 characters |

<a name="TelegramBot+pinChatMessage"></a>

### telegramBot.pinChatMessage(chatId, messageId, options)
Pins the specified message in a chat.
The bot must be an administrator in the supergroup or channel for this to work.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#pinchatmessage">Telegram Bot API - pinChatMessage</a>  

| Param | Type | Description |
| --- | --- | --- |
| chatId | <code>number</code> \| <code>string</code> | target chat id |
| messageId | <code>number</code> | the message to pin |
| options | <code>object</code> | optional parameters |

<a name="TelegramBot+unpinChatMessage"></a>

### telegramBot.unpinChatMessage(chatId)
Unpins the currently pinned message in a chat.
The bot must be an administrator in the supergroup or channel for this to work.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#unpinchatmessage">Telegram Bot API - unpinChatMessage</a>  

| Param | Type | Description |
| --- | --- | --- |
| chatId | <code>number</code> \| <code>string</code> | target chat id |

<a name="TelegramBot+getStickerSet"></a>

### telegramBot.getStickerSet(name)
Gets the specified sticker set.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#getstickerset">Telegram Bot API - getStickerSet</a>  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | the name of the sticker set |

<a name="TelegramBot+uploadStickerFile"></a>

### telegramBot.uploadStickerFile(userId, pngSticker)
Uploads a .png file with a sticker for later use in `createNewStickerSet` and `addStickerToSet`.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#uploadstickerfile">Telegram Bot API - uploadStickerFile</a>  

| Param | Type | Description |
| --- | --- | --- |
| userId | <code>number</code> | the owner |
| pngSticker | [<code>MultipartStream</code>](#MultipartStream) | multipart png sticker, must be up to 512 kilobytes in size,                          dimensions must not exceed 512px, and either width or height must be exactly 512px. |

<a name="TelegramBot+createNewStickerSet"></a>

### telegramBot.createNewStickerSet(userId, name, title, pngSticker, emojis, options)
Creates a new sticker set owned by a user.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#createnewstickerset">Telegram Bot API - createNewStickerSet</a>  

| Param | Type | Description |
| --- | --- | --- |
| userId | <code>number</code> | the owner |
| name | <code>string</code> | short name of whole sticker set, between 1 and 64 characters |
| title | <code>string</code> | title of the sticker, between 1 and 64 characters |
| pngSticker | [<code>MultipartStream</code>](#MultipartStream) | multipart png sticker, must be up to 512 kilobytes in size,                          dimensions must not exceed 512px, and either width or height must be exactly 512px. |
| emojis | <code>string</code> | one or more emoji corresponding to the sticker |
| options | <code>Object</code> | optional parameters |

<a name="TelegramBot+addStickerToSet"></a>

### telegramBot.addStickerToSet(userId, name, title, pngSticker, emojis, options)
Adds a sticker to an existing set owned by a user.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#addstickertoset">Telegram Bot API - addStickerToSet</a>  

| Param | Type | Description |
| --- | --- | --- |
| userId | <code>number</code> | the owner |
| name | <code>string</code> | short name of sticker set, between 1 and 64 characters |
| title | <code>string</code> | title of the sticker, between 1 and 64 characters |
| pngSticker | [<code>MultipartStream</code>](#MultipartStream) | multipart png sticker, must be up to 512 kilobytes in size,                          dimensions must not exceed 512px, and either width or height must be exactly 512px. |
| emojis | <code>string</code> | one or more emoji corresponding to the sticker |
| options | <code>Object</code> | optional parameters |

<a name="TelegramBot+setStickerPositionInSet"></a>

### telegramBot.setStickerPositionInSet(sticker, position)
Moves a sticker in a set created by the bot to a specific position.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#setstickerpositioninset">Telegram Bot API - setStickerPositionInSet</a>  

| Param | Type | Description |
| --- | --- | --- |
| sticker | <code>string</code> | file identifier of the sticker |
| position | <code>number</code> | zero-based position in the set |

<a name="TelegramBot+deleteStickerFromSet"></a>

### telegramBot.deleteStickerFromSet(sticker)
Deletes a sticker from a set.

**Kind**: instance method of [<code>TelegramBot</code>](#TelegramBot)  
**See**: <a href="https://core.telegram.org/bots/api#deletestickerfromset">Telegram Bot API - deleteStickerFromSet</a>  

| Param | Type | Description |
| --- | --- | --- |
| sticker | <code>string</code> | file identifier of the sticker |

