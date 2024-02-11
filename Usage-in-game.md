To be able to use the plugin ingame, make sure to have installed the plugin. If you are not sure how to do that, consider following the tutorial [here](https://github.com/DeveloperMxrlin/StreamInteraction/wiki/Installing) on our wiki.

After successfully installing the plugin, you should already be able to execute the command `/streaminteraction`.

If this is working, the plugin was installed correctly and you can use it.

## Commands

### Connect

`/stream connect <file> [identifier]` Use this command to connect to a livestream. You need to have [created a hook file](https://github.com/DeveloperMxrlin/StreamInteraction/wiki/Installing) for that which will be specified at _<file\>_. The parameter _[identifier]_ does not need to be specified, but if it is specified it searches for this specific identifier. Identifiers can be a username for tiktok, or a videoId for youtube.

VideoId's of youtube streams can look like this: **jfKfPfyJRdk**.

URL with the example VideoID would look something like this:
* https://www.youtube.com/watch?v=jfKfPfyJRdk
* https://youtu.be/jfKfPfyJRdk
* https://youtube.com/watch?v=jfKfPfyJRdk

### Disconnect

`/stream disconnect <file>` Use this command to disconnect from a livestream. Condition is to be connected to this live stream with the hook specified at _<file\>_. 

### List

`/stream list <file/hook>` Use this command to see a list of available hook files when setting _file_ as parameter, or to see a list of running live stream hooks when using _hook_ as a parameter.

### Help

`/stream help` Use this command to see all commands ingame and have a short explanation with them.

## Permissions

The command `/stream` and its subcommands are executable with the permission `streaminteraction.use`. This permission is usually granted when you have OP.