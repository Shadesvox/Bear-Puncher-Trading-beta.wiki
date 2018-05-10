### Setting up your license keys

Before starting the bot up we'll want to edit config.ini to enter your license information and so forth. If you're on Windows please make sure you use Notepad++ to open and edit config.ini! Download here: https://notepad-plus-plus.org/download/v7.5.6.html

The file will look this this:

![Config.ini](https://i.imgur.com/Pq4JDkc.png)

Set 'market' to either ETH or BTC.

Set 'pt_port' to the same port your ProfitTrailer is on. This is 8081 by default and can be found in application.properties as well.

Set 'pt_license' to your ProfitTrailer license key. It is also found in application.properties.

Save the file.

The settings for config.ini trading values are outlined in the 'Trading Configuration' section.

### Configuring your indicators / strategy if desired
The bot comes with a default strategy we have developed and tested. It is a working and profitable strategy, but we highly encourage everyone to get creative and come up with their own. 
**We are developers building a framework for strategies to be developed on - we are not professional traders ourselves.**

See full details on setting up your own indicators here:
[Configuring Indicators](https://github.com/Alkurand/Bear-Puncher-Trading-beta/wiki/Configuration)

### Starting your bot for the first time
Open a command prompt and navigate to your Bearpuncher folder

You can either run Bearpuncher through pm2 with:
```
pm2 start pm2-bearpuncher.json
```

OR 

In command prompt or terminal and then type - 
```
python bearpuncher.pyz
```
#Note - if you use this method you MUST leave the command prompt window open or the bot will close.


You should see the bot start up! That's it!