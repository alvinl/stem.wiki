This is a detailed guide on installing and configuring [Stem](https://github.com/Alvinlz/stem) on Mac OS X. If any problems arise while installing feel free to [add me](http://steamcommunity.com/id/alvinlz/) on steam for help.

## 1) Node.js
[Stem](https://github.com/Alvinlz/stem) requires Node.js v0.10.x and above. If you already have Node.js installed you can skip this section.

1. If you are running a Mac you can go ahead and download the installer from [Node.js's website](http://nodejs.org/). Just click on install to download the installer once you are on the site.
2. Run the installer and you'll have Node.js installed

## 2) Xcode
[Stem](https://github.com/Alvinlz/stem) has a package that requires the Command Line Tools package that comes bundled with Xcode.

1. Open up the App Store app & search for Xcode.   
2. Install Xcode (It's free), the download may take some time.
3. Open Xcode and go into it's preferences.
4. Click on the "Downloads" tab and install "Command Line Tools".

## 3) Stem
Now that we have everything setup we can go ahead and download the bot.

1. Open up Terminal
2. Run `git clone https://github.com/Alvinlz/stem.git` to download the bot.
  - You can also download the bot as a zip or tar from bot's [Github page](https://github.com/Alvinlz/stem).
3. Run `cd stem` to go into the bot directory.
4. Run `npm install` to install the packages the bot needs.
5. Rename the config.example.json file to config.json and edit it to your needs
  - Configuration guide here
6. Run `node app.js` to start the bot
7. To configure the bot read the configuring guide [here](https://github.com/Alvinlz/stem/wiki/Configuring-the-bot)