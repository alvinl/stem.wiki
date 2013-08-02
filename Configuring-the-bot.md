Edit the config.json file to configure the bot.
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
## Properties

#### botname
The displayname of the bot. If left empty it will use the previous displayname.

#### username
The Steam username of the bot.

#### password
The Steam password of the bot.

#### admins
An array of 64bit user id's of people that will have admin access.

#### autoAccept
This defines wether or not the bot auto accepts friend requests. By default it is set to false.

#### idle
This controls idling for the bot. If set to `true` the bot will idle the games in the `idleGames` property.

#### idleGames
An array containing the Game ID's of the games the bot should idle.
  - You can find the Game ID of a certain game by searching for the game [here](http://steamdb.info/search/).

#### debug
Turns debug mode on or off.

#### tradeWhitelist
Contains settings for the bot's trading whitelist.

<table>
    <tr>
        <th>Property</th>
        <th>Value</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>enabled</td>
        <td>true / false</td>
        <td>Turns trading whitelist on or off.</td>
    </tr>
    <tr>
        <td>whitelist</td>
        <td>array</td>
        <td>An array containing 64bit user id's of those that can trade the bot.</td>
    </tr>
    <tr>
        <td>denyMessage</td>
        <td>string</td>
        <td>A string containing a message for any user that try's to trade the bot and isn't on the whitelist.</td>
    </tr>
</table>

#### scrapbank
Enable or disable scrapbanking. Set to false by default.

#### timeout
Amount of time in seconds for a trading session (admins not affected). Defaults to no time limit.

#### trade
Contains settings for trade properties.

<table>
    <tr>
        <th>Property</th>
        <th>Value</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>welcomeMsg</td>
        <td>string</td>
        <td>A message the bot will say when a new trading session starts.
            Additional variables can also be used  in this message:<br/>
            <code>%scrap</code> amount of scrap the bot has<br/>
            <code>%reclaimed</code> amount of reclaimed the bot has<br/>
            <code>%refined</code> amount of refined the bot has<br/>
            <code>%items</code> amount of tradable items the bot has
        </td>
    </tr>
    <tr>
        <td>endMsg</td>
        <td>string</td>
        <td>A message the bot will say when a trading session ends.
            Additional variables can also be used  in this message:<br/>
            <code>%amountTraded</code> amount of items received.
        </td>
    </tr>
</table>