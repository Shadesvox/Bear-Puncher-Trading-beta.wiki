## Connecting to your VPS
**If you're unfamiliar with connecting to and working with a VPS I would highly recommend watching our tutorial video. It walks you through buying a VPS all the way to having the bot running. **

If the computer you're using to connect to your VPS runs Windows you will need to download two programs to connect and interact with your VPS.

[PuTTy](https://the.earth.li/~sgtatham/putty/latest/w64/putty-64bit-0.70-installer.msi)(to connect)
[WinSCP](https://winscp.net/download/WinSCP-5.13.3-Setup.exe) (to transfer files)

Once these have been downloaded and installed we can connect to our VPS.

First open PuTTy and fill in as seen below:  

![](https://s15.postimg.cc/f6fqk2wsb/Pu_TTY.png)

## Downloading the bot
Head on over to [Latest Release Download](https://github.com/Alkurand/Bear-Puncher-Trading-beta/releases/download/v0.2.4/bearpunchtrader_windows.zip) and save the zip file somewhere handy.

Open up the zip file and copy the contents into a folder.

## Download Notepad++
Notepad on Windows does not format nicely and it's best to use Notepad++ when editing files like this. You can get Notepad++ here: [Download Notepad++](https://notepad-plus-plus.org/repository/7.x/7.5.8/npp.7.5.8.Installer.exe)

## Setup your license keys
In your Bearpuncher folder you will find 'keys.ini'. Right-click this file and select 'Edit with Notepad++' from the menu.

Fill in the information as follows

> exchange_public_key = your binance api key  
> exchange_private_key = your binance secret key  
> license = your bearpuncher license you received via email when you purchased the bot

After filling this info in save the file and close it.

## Configure your trading settings
Right click 'config.ini' and edit with Notepad++ just as before.

This file controls everything the bot does. The current configuration settings are examples and we encourage you to change them. 

You can find a detailed description of each option here:
[Configurations Explained](https://github.com/Alkurand/Bear-Puncher-Trading-beta/wiki/Configurations-Explained)

## Starting the bot
After you've setup your strategy in config.ini you're ready to start the bot! 

Simply double click 'bearpuncher.exe' and a window will open up.

You will have a few prompts since it's your first time running.

- Read and accept the Terms of Service (type 'y' and then enter)
- Create your username and password
  - Type your username at the prompt (it's case sensitive) and hit enter.
  - Type your password, hit enter, confirm password, hit enter.

Note: It's normal not to see your password as you type it in.

Once you've created your username and password the bot will start! 

At this point you can open up your internet browser of choice and head on over to [http://localhost:5000](http://localhost:5000) and login for the first time with the username and password you just created!

**Note: If you're running the bot on a remote Windows VPS you will need to navigate to yourserveripaddress:5000 instead**

## Next steps
- Check out the documentation for how to work with the web interface.
  - WEB INTERFACE DOC LINK
- Join us on Discord for strategy discussion and support
  - [Join our Discord](https://discord.gg/9tKtBv7)

