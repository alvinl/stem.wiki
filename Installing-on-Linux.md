This is a detailed guide on installing [Stem](https://github.com/Alvinlz/stem) on Mac OS X. If any problems arise while installing feel free to [add me](http://steamcommunity.com/id/alvinlz/) on steam for help.

## 1) Node.js
The bot requires Node.js v0.10.x and above. There is a fantastic guide to installing Node.js on linux [here](https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager). Pick your linux distro and follow the instructions.

## 2) Stem
Once we have Node installed we can begin setting up the bot.

1. `sudo apt-get install git build-essential` We'll need git and build-essential in order to clone the repo and then install its dependencies.
2. `git clone https://github.com/alvinl/stem` clone the repo
3. `cd stem` go into the stem folder
4. `sudo npm install` install the needed packages for the bot
5. Create a config file named config.json. You can use the provided config.json.example as a reference.
  - Config guide [here](https://github.com/alvinl/stem/wiki/Configuring-the-bot)
6. Run `node bin/stem <path/to/config.json>` to start the bot
  - Example: `node bin/stem config.json`
7. It will most likely ask you for a Steam Auth code to input, check your email and input it into the bot.