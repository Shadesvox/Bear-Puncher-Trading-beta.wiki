## Downloading the bot
Head on over to [Latest Release Download](https://github.com/Alkurand/Bear-Puncher-Trading-beta/releases/download/v0.2.4/bearpunchtrader_windows.zip) and save the zip file somewhere handy.

Open up the zip file and copy the contents into a folder.

## Download Notepad++
Notepad on Windows does not format nicely and it's best to use Notepad++ when editing files like this. You can get Notepad++ here: [Download Notepad++](https://notepad-plus-plus.org/repository/7.x/7.5.8/npp.7.5.8.Installer.exe)

## Configure your trading settings
Right click 'config.ini' and select 'Edit with Notepad++' from the menu.

This file controls everything the bot does. The current configuration settings are examples and we encourage you to change them. 

You can find a detailed description of all the options in config.ini here:
[Configurations Explained](https://github.com/Alkurand/Bear-Puncher-Trading-beta/wiki/Configurations-Explained)

You can find details on how to setup a strategy here:
[Strategy Setup](https://github.com/Alkurand/Bear-Puncher-Trading-beta/wiki/Strategy-Setup)

## Starting the bot
After you've setup your strategy in config.ini you're ready to start the bot! 

Simply double click 'bearpuncher.exe' and a window will open up. 

You will have a few prompts since it's your first time running.

- Read and accept the Terms of Service (type 'y' and then enter)
- Create your username and password
  - Type your username at the prompt (it's case sensitive) and hit enter.
  - Type your password, hit enter, confirm password, hit enter.
  - Note: It's normal not to see your password as you type it in.
- Enter your Binance API Key (Copy-> Right click anywhere in the Bearpuncher window to paste), hit enter
- Enter your Binance API Secret - copying over same as above
- Enter your Bearpuncer license key - copying over same as above

Once you've filled in the above info the bot will start! It will take 30 seconds to a minute for
the bot to populate candles and launch the web interface.

At this point you can open up your internet browser of choice and head on over to [http://localhost:5000](http://localhost:5000) and login for the first time with the username and password you just created!

**Note: If you're running the bot on a remote Windows VPS you will need to navigate to yourserveripaddress:5000 instead**

If you're running into errors or Bearpuncher closes right after you start it head over to our common errors for solutions:
-common errors

## Next steps
- Join us on Discord for strategy discussion and support
  - [Join our Discord](https://discord.gg/9tKtBv7)

