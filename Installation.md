# Welcome to Bearpuncher Trading!
Bearpunch Trader is a buy addon for the popular ProfitTrailer bot.

## Automatic Installation
If you're running Ubuntu, Windows, or Mac OSX you can simply use our installation script to automatically set everything up for you. You will however need the following information during the install:

* Your Bearpuncher license
* Your ProfitTrailer license (example: 1ba44ef1f2a66ce4d00582f4139bc1e4)
* Your trading enabled API key and API secret

You can download Bearpuncher here:
https://github.com/Alkurand/Bear-Puncher-Trading-beta/releases/tag/v0.1

In order to setup simply run the appropriate installer in /Installers/

**Windows:**
```
Right-Click setup.exe and 'Run As Administrator'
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
We assume you already have all ProfitTrailer dependencies installed! If you do not please navigate to the PT wiki and install it first.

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

sudo apt-get install python3-pip

sudo -H pip3 install pandas

sudo -H pip3 install Ta-LIB

sudo -H pip3 install python-binance


sudo wget [URL to our repo]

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

Open a command prompt-

```
cd C:\directory-where-you-extracted-bearpuncher-to
cd Installers
cd Windows

pip install TA_Lib-0.4.17-cp36-cp36m-win-amd64.whl

pip install pandas

pip install python-binance

```

### Once installed please read [Configuring and Running the Bot](https://github.com/Alkurand/Bear-Puncher-Trading-beta/wiki/First-Time-Run---Initial-Setup)

## Mac OSX