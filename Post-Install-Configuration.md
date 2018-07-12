### Setting up your license keys and password

The first thing to do is edit keys.ini and add your own license key/API key info. If you're on Windows please make sure you use Notepad++ to open and edit keys.ini! Download here: https://notepad-plus-plus.org/download/v7.5.6.html

In keys.ini you will see 5 different things you need to set. 

* exchange_public_key (The public part of the Exchange API key)

* exchange_private_key (The private/secret part of the Exchange API key)

* license (Your Bearpuncher license key)

* site_user (The username you want to use to login to the web interface)

* site_pass (The password you wish to use to login to the web interface)

### Configuring your indicators / strategy if desired
The bot comes with a default strategy we have developed and tested. It is a working and profitable strategy, but we highly encourage everyone to get creative and come up with their own. 
**We are developers building a framework for strategies to be developed on - we are not professional traders ourselves.**

See full details on setting up your own indicators here:
[Strategy Setup](https://github.com/Alkurand/Bear-Puncher-Trading-beta/wiki/Strategy-Setup)

### Configuring your buy, sell, and DCA settings
Head on over to [Understanding Config.ini](https://github.com/Alkurand/Bear-Puncher-Trading-beta/wiki/Understanding-Config.ini)

### Starting your bot for the first time
Open a command prompt and navigate to your Bearpuncher folder

You can either run Bearpuncher through pm2 with:
```
pm2 start pm2-bearpuncher.json
```
OR

#### Windows:
```
Double click to run 'main.exe'
```

#### Linux:
From inside your Bearpuncher folder run 
```
./main
```

If you get an error trying to run main you may need to change permissions like so:

```
sudo chmod +x main
```
You should see the bot start up! That's it!