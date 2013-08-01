You can configure the bot by editing the config.json file. Below is an example of a config.json.
```json
{
  "botname": "StemBot",
  "username": "bot username",
  "password": "bot password",
  "admins": ["76561198042819371", "203819413413"],
  "autoAccept": true,
  "idle": true,
  "idleGames": [440],
  "debug": false,
  "tradeWhitelist": {
    "enabled": false,
    "whitelist": ["76561198042819371"],
    "denyMessage": "nah brah"
  },
  "scrapbank": false,
  "timeout": 120,
  "trade": {
    "welcomeMsg": "Hello there! I currently have %scrap scrap, %reclaimed reclaimed and %items items.",
    "endMsg": "Thanks for trading with us! You donated %amountTraded items!"
  }
}
```
Below is an explanation of what each setting does
#### Settings with a * are required
- `botname` will change the bot's displayname
- `username`* the bot's steam username
- `password`* the bot's steam password
- `admins` is an array of 64bit user-id's for each admin
- `autoAccept` set to `true` to auto accept friend requests
- `idle` set this to true if you want to idle games that are in the `idleGames` array
- `idleGames` an array of app id's of games you want to idle
  - you can find the app id of a game you want by searching for the game [here](http://steamdb.info/search/)
  - you can only idle games that are in your steam account
- `debug` setting this to true will set the bot to debug mode
- `tradeWhitelist` contains settings for a trade whitelist
  - `enabled` set to true if you want to enable a trade whitelist
  - `whitelist` an array of 64bit id's of people the bot will trade
  - `denyMessage` a custom deny message if the client isn't on the whitelist
- `scrapbank` if set to true the bot will act as a Scrapbanker
- `timeout` set a timer for how long a trade can last, if this is empty the trade will not have a limit
- `trade` contains settings for general trading
  - `welcomeMsg` if this is set, the bot will say this message when a new trading session starts
     - `%scrap` a variable that show's the bot's scrap amount
     - `%reclaimed` a variable that show's the bot's reclaimed metal amount
     - `%refined` a variable that show's the bot's refined metal amount
     - `%items` a variable that show's the amount of (tradable) items in the bot
  - `endMsg` a message to say when a trade ends with item's exchanged
     - `%amountTraded` a variable that show's the amount of items recieved