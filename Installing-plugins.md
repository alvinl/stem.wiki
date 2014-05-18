## Installing plugins
To install plugins you will first need to create a file called `plugins.json` in the same folder that `config.json` is in. You will then need to install the plugin via npm or the plugin maintainers method. Then simply add the plugins name to your `plugins.json` file along with any other configuration properties for that plugin. 

### Example plugin install
The following example will install [Stem Admin Commands](https://github.com/Alvinlz/stem-admin-commands) and [Stem Friends](https://github.com/Alvinlz/stem-friends)

1. `$ npm install git://github.com/alvinlz/stem-admin-commands.git git://github.com/alvinlz/stem-friends.git`
2. Edit your `plugins.json` file to look similar to the following
```json
{
  "stem-admin-commands": {},
  "stem-friends": {
    "autoaccept": true
  }
}
```
Start the bot and you should see that the 2 plugins have been loaded successfully. The bot will auto accept all friends requests and you should have access to the `help` command.