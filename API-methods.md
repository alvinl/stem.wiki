The following methods can be accessed via `Stem.api`

* [`postComment`](https://github.com/alvinl/stem/wiki/API-methods#postcommentsteamid-comment-cb)
* [`isAdmin`](https://github.com/alvinl/stem/wiki/API-methods#isadminsteamid)
* [`validateSteamID`](https://github.com/alvinl/stem/wiki/API-methods#validatesteamidsteamid)
* [`validateTrade`](https://github.com/alvinl/stem/wiki/API-methods#validatetrade)
* [`setupRequest`](https://github.com/alvinl/stem/wiki/API-methods#setuprequestcookies)
* [`addCommand`](https://github.com/alvinl/stem/wiki/API-methods#addcommandcommand-commandhandler-commandpermission)
* [`addTradeCommand`](https://github.com/alvinl/stem/wiki/API-methods#addtradecommandcommand-commandhandler-commandpermission)
* [`addHandler`](https://github.com/alvinl/stem/wiki/API-methods#addhandlereventtype-eventname-eventhandler)
* [`request`](https://github.com/alvinl/stem/wiki/API-methods#request)

### postComment(steamID, comment, cb)
Posts a comment to a users Steam profile. Note that you will have to wait until the `communityReady` event has been emitted from `Stem` or the bot has been logged into the Steam Community.

**Arguments**
* `steamID` (String) - The SteamID of the user to post the comment to.
* `comment` (String) - The comment to post.
* `callback(err, commentPosted)` - Callback function
  * `err` (Error) - Error encountered during the process
  * `commentPosted` (Bool) - Whether or not the comment was posted. Failure can indicate that the request was not yet authenticated.

**Example**
```js
Stem.api.postComment('76561198042819371', 'Thanks for using our service!', function (err, commentPosted) {

  if (err)
    return Stem.log.error(err.stack);

  Stem.log.info('Was comment posted:', commentPosted);

});
```

### isAdmin(steamID)
Returns the given SteamID's admin status as a Boolean by checking if the SteamID exists in the `admins` array in the users config.

**Arguments**
* `steamID` (String) - The SteamID to check

**Example**
```js
Stem.config.admins = ['76561198042819371'];

Stem.api.isAdmin('76561198042819371'); // Returns true
Stem.api.isAdmin('76561198007932547'); // Returns false
```

### validateSteamID(steamID)
Returns true if the given steamID is a valid 64 bit SteamID and false otherwise.

**Arguments**
* `steamID` (String) - SteamID to validate

**Example**
```js
Stem.api.validateSteamID('76561198042819371'); // Returns true
Stem.api.validateSteamID('invalidID'); // Returns false
```

### validateTrade()
Checks if the items tracked from the trade events (`Stem.trade.eventItems`) matches the real items placed into the trade from the user (`Stem.botTrade.themAssets`). This should be called on the `ready` event to make sure there was no 'quickswitch' attempt and that the trade is valid.

**Example**

`ready` event handler
```js
module.exports = function () {

  var Stem         = this,
      isTradeValid = Stem.api.validateTrade();

  // Items don't match up, cancel trade
  if (!isTradeValid) {
    
    Stem.bot.sendMessage(Stem.trade.client, 'There was an error validating the trade, please try again.')
    return Stem.botTrade.cancel();

  }

};
```

### setupRequest(cookies)
Sets up the request object in `Stem.api.request` with the provided cookies. This is called by Stem once the `webSession` event is emitted.

**Arguments**
* `cookies` (Array) - The cookies to use to setup the request object. These can be obtained by calling `Stem.bot.webLogOn`.

**Example**

`webSession` event handler
```js
module.exports = function (sessionID) {

  var Stem = this;

  // Login to Steam Community
  Stem.bot.webLogOn(function (cookies) {

    // Setup the request object in `Stem.api.request`
    Stem.api.setupRequest(cookies);

  });

};
```

### addCommand(command, commandHandler, commandPermission)
Adds a command that can be called by messaging the bot. The command can also be restricted to admins only.

**Arguments**
* `command` (String) - The command to listen for.
* `commandHandler(steamID, args)` (Function) - The callback to use when the command is called.
  * `steamID` (String) - The SteamID of the user who called the command.
  * `args` (Array) - An array of arguments passed after the command
* `commandPermission` (Bool) - Should this command be restricted to admins only.

**Example**
```js
// Create a public `help` command
Stem.api.addCommand('help', function (steamID, args) {

  // If the user uses the command: `help 1 2 3`, args will be ['1', '2', '3']
  console.dir(args);

  // Respond to the person who called the command
  return Stem.bot.sendMessage(steamID, 'No help available');

});

// Create a `admin help` command for admins
Stem.api.addCommand('admin help', function (steamID, args) {

  // If the user uses the command: `admin help 1 2 3`, args will be ['1', '2', '3']
  console.dir(args);

  // Respond to the person who called the command
  return Stem.bot.sendMessage(steamID, 'No admin help available');

}, true);
```

### addTradeCommand(command, commandHandler, commandPermission)
This method is the same as [.addCommand](https://github.com/alvinl/stem/wiki/API-methods#addcommandcommand-commandhandler-commandpermission) with the exception that it listens for commands in the trade chat window.

**Arguments**
* `command` (String) - The command to listen for.
* `commandHandler(steamID, args)` (Function) - The callback to use when the command is called.
  * `steamID` (String) - The SteamID of the user who called the command.
  * `args` (Array) - An array of arguments passed after the command
* `commandPermission` (Bool) - Should this command be restricted to admins only.

**Example**
```js
// Create a `help` trade command
Stem.api.addTradeCommand('help', function (steamID, args) {

  // If the user uses the command: `help 1 2 3`, args will be ['1', '2', '3']
  console.dir(args);

  // Respond to the person who called the command
  return Stem.bot.sendMessage(steamID, 'Available commands:\n' +
                                       'Add item <itemName>\n' + 
                                       'Remove item <itemName>');

});
```

### addHandler(eventType, eventName, eventHandler)
This will attach a function to an event while passing `Stem` as `this`.

**Event emitters**:
* `Stem.bot` - https://github.com/seishun/node-steam#events
* `Stem.botTrade` - https://github.com/seishun/node-steam-trade#events

**Arguments**
* `eventType` (String) - The event emitter to attach to. Can be one of the following: `bot`, `botTrade` or `stem`
* `eventName` (String) - The event name to listen for. Event names for each module can be found on their Github repo.
* `eventHandler` (Function) - The function that will execute when the event is emitted.

**Example**
```js
// Attach a event listener for `Stem.bot` that listens for the `tradeProposed` event.
Stem.api.addHandler('bot', 'tradeProposed', function (tradeID, steamID) {

  // `Stem` is binded to `this`
  var Stem = this;

  // Deny trade request if user is not an admin
  if (!Stem.api.isAdmin(steamID))
    return Stem.bot.respondToTrade(tradeID, false);

  return Stem.bot.respondToTrade(tradeID, true);

});
```

### request()
This is just a wrapper around the `request` module that can make authenticated requests once cookies are setup.

**Arguments**
* See [here](https://github.com/mikeal/request)

**Example**
```js
// Fetch recently completed market transactions
Stem.api.request('http://steamcommunity.com/market/recentcompleted', function (err, response body) {


});
```