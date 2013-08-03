This is a detailed guide on installing [Stem](https://github.com/Alvinlz/stem) on Mac OS X. If any problems arise while installing feel free to [add me](http://steamcommunity.com/id/alvinlz/) on steam for help.

## 1) Node.js
The bot requires Node.js v0.10.x and above. There is a fantastic guide to installing Node.js on linux [here](https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager). Pick your linux distro and follow the instructions.

## 2) Stem
Once we have Node installed we can begin setting up the bot.

1. `sudo apt-get install git` we must first install git to download the bot. 
  - The `apt-get` part can vary deepening on what linux distro you are using.
2. `git clone https://github.com/Alvinlz/stem.git` download the bot from github
3. `cd stem` go into the stem folder
4. `sudo npm install` install the needed packages for the bot
5. Create a config file named config.json. You can use the provided config.json.example as a reference.
6. `node app.js` to start the bot
7. It will most likely ask you for a Steam Auth code to input, check your email and input it into the bot.
8. Sit back and relax as the bot start's up.

## 3) Configuring
Read the wiki page for [configuring the bot](https://github.com/Alvinlz/stem/wiki/Configuring-the-bot).

## 4) Commands
Visit [this wiki page](https://github.com/Alvinlz/stem/wiki/Commands) for a list of all bot commands and what they do.

# Video Guide
(coming soon)