### Setting up your license keys

The first thing to do is edit keys.ini and add your own license key/API key info. If you're on Windows please make sure you use Notepad++ to open and edit keys.ini! Download here: https://notepad-plus-plus.org/download/v7.5.6.html

In keys.ini you will see 3 different things you need to set. 

* exchange_public_key (The public part of the Exchange API key)

* exchange_private_key (The private/secret part of the Exchange API key)

* license (Your Bearpuncher license key)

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
Note - if you run it with python rather than pm2 you must leave the command prompt window open.

You should see the bot start up! That's it!