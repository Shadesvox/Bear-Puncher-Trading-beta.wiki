# Welcome to Bearpuncher Trading!
Bearpunch Trader is a simple, yet powerful automated trading bot.

## Installation
Before we get started please make sure you have:

* Your Bearpuncher license
* Your trading enabled API key and API secret

You can download Bearpuncher here:
https://github.com/Alkurand/Bear-Puncher-Trading-beta/releases/tag/v0.2.4

**Windows:**
```
Extract the contents of the zip file to your preferred location.

Head over to [Understanding Config.ini](https://github.com/Alkurand/Bear-Puncher-Trading-beta/wiki/Understanding-Config.ini) to setup your buy/sell configurations.

Head over to [Post Install Configuration](https://github.com/Alkurand/Bear-Puncher-Trading-beta/wiki/Post-Install-Configuration) to setup your license keys and password.
```
**Linux:**
```
sudo bash setuplite.sh
```
_#Note - if the above doesn't work you may need to run 'sudo chmod +x setuplite.sh'_

### **Once installed please read [Configuring and Running the Bot](https://github.com/Alkurand/Bear-Puncher-Trading-beta/wiki/First-Time-Run---Initial-Setup)**

# Manual Installation
If you run an unsupported Linux distribution or would rather manually install you will need to download BPT from [download zip file].

## Linux


In Terminal run the following commands in the order listed-

```bash
sudo mkdir /var/opt/Bearpuncher

cd /var/opt/Bearpuncher

sudo wget http://prdownloads.sourceforge.net/ta-lib/ta-lib-0.4.0-src.tar.gz

tar -zxvf ta-lib-0.4.0-src.tar.gz

sudo rm ta-lib-0.4.0-src.tar.gz

cd ta-lib

#If you're logged in as 'root' delete the --prefix=/usr part of this command
./configure --prefix=/usr

make

sudo make install

```

### **Once installed please read [Configuring and Running the Bot](https://github.com/Alkurand/Bear-Puncher-Trading-beta/wiki/First-Time-Run---Initial-Setup)**



## Windows
Download the Bearpuncher zip file here:
[link]

Extract the contents of the zip file to your preferred location.

Download TA-Lib http://prdownloads.sourceforge.net/ta-lib/ta-lib-0.4.0-msvc.zip

Extract TA-Lib to C:\ta-lib

Download and install Python:
https://www.python.org/ftp/python/3.6.5/python-3.6.5-amd64.exe

**When installing Python make sure that you check the box to install 'pip'! **


### Once installed please read [Configuring and Running the Bot](https://github.com/Alkurand/Bear-Puncher-Trading-beta/wiki/First-Time-Run---Initial-Setup)
