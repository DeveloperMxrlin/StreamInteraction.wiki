After successfully [installing the plugin](https://github.com/DeveloperMxrlin/StreamInteraction/wiki/Installing) and restarting the server there should be a directory called `StreamInteraction` placed in your plugins directory. 

In that directory there should be a `hooks` directory. All your hooks will be in there. If installed successfully, there should be a `tiktoktemplate.yml` and a `youtubetemplate.yml` file created.

# Creating your own file hook

To create your own file hook, create a new file in the `hooks` directory. The File should be created as a YAML (.yml) File. Choose an appropiate editor for that, such as the famous editor [Notepad++](https://notepad-plus-plus.org).

## Types

Currently there are two types to choose from:
* [TIKTOKLIVE](https://github.com/DeveloperMxrlin/StreamInteraction/wiki/Setting-up-file-hooks#creating-a-tiktok-livestream-hook)
* [YOUTUBELIVE](https://github.com/DeveloperMxrlin/StreamInteraction/wiki/Setting-up-file-hooks#creating-a-youtube-livestream-hook)

After successfully creating the file, you will need to specify the type of the hook.

## Creating a TikTok Livestream Hook

If you choose to create a TikTok Livestream hook, you need to specify the _type_ as a _TIKTOKLIVE_ and specify a default _username_. That username will be used for a quick-connect via the [ingame command](https://github.com/DeveloperMxrlin/StreamInteraction/wiki/Usage-in-game#commands) `/streaminteraction connect <file>`.

```
type: TIKTOKLIVE
username: DeveloperMxrlin
```

Now you need to create events, the hook will listen for. To do such, first create a new section called `events`.
In there, the next key will be irrelevant so you can call it any way you like. It is suggested to chose a appropiate key name to keep overview.

Now, after opening the `events` section and your own section, specify a _type_ and _listener_. A _type_ is the type of the event it will listen for. Learn more in the [next section](https://github.com/DeveloperMxrlin/StreamInteraction/wiki/Setting-up-file-hooks#event-types). The _listener_ key contains a string list, with commands. Learn more about that [here](https://github.com/DeveloperMxrlin/StreamInteraction/wiki/Minecraft-Commands).

It could look something like this:

```
events:
  irrelevant:
    type: COMMENT
    listener:
    - 'send @a chat &6%user% chatted: %text%'
```

This would listen for the event type **COMMENT**, and when it is triggered, it triggers the actions specified in the _listener_ key. In this example it would send everyone in the minecraft server via the chat the message _"%user% chatted: %text"_. Learn more about how the minecraft commands work [here](https://github.com/DeveloperMxrlin/StreamInteraction/wiki/Minecraft-Commands).

### Event Types

The following list is structured like this: **EVENT NAME**, _Placeholders_, Description

* **RECONNECTING**, _none_, Event is triggered when the hook tries to reconnect to the livestream.
* **ERROR**, _%error_message%_, Event is triggered when there is an error trying to connect to the livestream.
* **CONNECTED**, _none_, Event is triggered when the hook successfully connects to the livestream.
* **DISCONNECTED**, _%reason%_, Event is triggered when the hook disconnected from the livestream. 
* **COMMENT**, _%user%; %text%_, Event is triggered when a user comments on a livestream.
* **ROOMINFO**, _%id%; %host%; %title%; %likes%; %viewer%_, Event is triggered when the RoomInfo got updated such as likes, viewers, ranking...
* **GIFT**, _%user%; %gift%; %combo%_, Event is triggered when user sends gifts
* **SUBSCRIBE**, _%user%_, Event is triggered when the user subscribes.
* **FOLLOW**, _%user%_, Event is triggered when the user follows.
* **LIVEENDED**, _none_, Event is triggered when the livestream ended.
* **LIVEUNPAUSED**, _none_, Event is triggered when the livestream is unpaused.
* **LIVEPAUSED**, _none_, Event is triggered when the livestream is paused.
* **QUESTION**, _%user%; %question%; %questionid%_, Event is triggered when someone asks a question.
* **SHARE**, _%user%; %shares%_, Event is triggered when a user shares the livestream.
* **EMOTE**, _%user%_, Event is triggered when a subscriber sends an emote (sticker).
* **JOIN**, _%user%; %users%_, Event is triggered when a user joins the livestream.
* **LIKE**, _%user%; %likes%; %total_likes%_, Event is triggered when a user likes the livestream. (May not always be triggered when many people like)

### Finished TikTok Livestream Hook

A finished TikTok Livestream hook, that awaits comments from a livestream and prints them into the minecraft server chat could look something like this:

```
type: TIKTOKLIVE
username: DeveloperMxrlin
events:
  onemoji:
    type: COMMENT
    listener:
    - 'send @a chat &6%user% chatted: %text%'
```

## Creating a YouTube Livestream Hook

If you choose to create a YouTube Livestream hook, you need to specify the _type_ as a _YOUTUBELIVE_ and specify a default _videoId_. That videoId will be used for a quick-connect via the [ingame command](https://github.com/DeveloperMxrlin/StreamInteraction/wiki/Usage-in-game#commands) `/streaminteraction connect <file>`.

```
type: YOUTUBELIVE
videoID: jfKfPfyJRdk
```

Now you need to create events, the hook will listen for. To do such, first create a new section called `events`.
In there, the next key will be irrelevant so you can call it any way you like. It is suggested to chose a appropiate key name to keep overview.

Now, after opening the `events` section and your own section, specify a _type_ and _listener_. A _type_ is the type of the event it will listen for. Learn more in the [next section](https://github.com/DeveloperMxrlin/StreamInteraction/wiki/Setting-up-file-hooks#event-types). The _listener_ key contains a string list, with commands. Learn more about that [here](https://github.com/DeveloperMxrlin/StreamInteraction/wiki/Minecraft-Commands).

It could look something like this:

```
events:
  irrelevant:
    type: COMMENT
    listener:
    - 'send @a chat &6%user% chatted: %text%'
```

This would listen for the event type **COMMENT**, and when it is triggered, it triggers the actions specified in the _listener_ key. In this example it would send everyone in the minecraft server via the chat the message _"%user% chatted: %text"_. Learn more about how the minecraft commands work [here](https://github.com/DeveloperMxrlin/StreamInteraction/wiki/Minecraft-Commands).

### Event Types

The following list is structured like this: **EVENT NAME**, _Placeholders_, Description

* **RECONNECTING**, _none_, Event is triggered when the hook tries to reconnect to the livestream.
* **ERROR**, _%error_message%_, Event is triggered when there is an error trying to connect to the livestream.
* **CONNECTED**, _none_, Event is triggered when the hook successfully connects to the livestream.
* **DISCONNECTED**, _%reason%_, Event is triggered when the hook disconnected from the livestream. 
* **COMMENT**, _%user%; %text%_, Event is triggered when a user comments on a livestream.
* **ROOMINFO**, _%id%; %host%; %title%; %likes%; %viewer%_, Event is triggered when the RoomInfo got updated such as likes, viewers, ranking...
* **GIFT**, _%user%; %gift%; %combo%_, Event is triggered when user sends gifts
* **SUBSCRIBE**, _%user%_, Event is triggered when the user subscribes.
* **FOLLOW**, _%user%_, Event is triggered when the user follows.
* **LIVEENDED**, _none_, Event is triggered when the livestream ended.
* **LIVEUNPAUSED**, _none_, Event is triggered when the livestream is unpaused.
* **LIVEPAUSED**, _none_, Event is triggered when the livestream is paused.
* **QUESTION**, _%user%; %question%; %questionid%_, Event is triggered when someone asks a question.
* **SHARE**, _%user%; %shares%_, Event is triggered when a user shares the livestream.
* **EMOTE**, _%user%_, Event is triggered when a subscriber sends an emote (sticker).
* **JOIN**, _%user%; %users%_, Event is triggered when a user joins the livestream.
* **LIKE**, _%user%; %likes%; %total_likes%_, Event is triggered when a user likes the livestream. (May not always be triggered when many people like)

### Finished TikTok Livestream Hook

A finished TikTok Livestream hook, that awaits comments from a livestream and prints them into the minecraft server chat could look something like this:

```
type: TIKTOKLIVE
username: DeveloperMxrlin
events:
  onemoji:
    type: COMMENT
    listener:
    - 'send @a chat &6%user% chatted: %text%'
```


# Using your (own) file hooks

To be able to use your own file hooks, join your minecraft server that has [installed](https://github.com/DeveloperMxrlin/StreamInteraction/wiki/Installing) the plugin.

Then execute the command `/streaminteraction connect <live> [identifier]`. To learn more about the ingame commands work, click [here](https://github.com/DeveloperMxrlin/StreamInteraction/wiki/Usage-in-game#commands).