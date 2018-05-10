# Welcome to Bearpuncher Trading!
Bearpunch Trader is a buy addon for the popular ProfitTrailer bot.

## Automatic Installation
If you're running Ubuntu, Windows, or Mac OSX you can simply use our installation script to automatically set everything up for you. You will however need the following information during the install:

* Your Bearpuncher license
* Your ProfitTrailer license (example: 1ba44ef1f2a66ce4d00582f4139bc1e4)
* Your trading enabled API key and API secret

You can download Bearpuncher here:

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

### Manual Installation
If you run an unsupported Linux distribution or would rather manually install you will need to download BPT from [download zip file].

#### Linux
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

cd [our repo folder name]

sudo wget [URL to our repo]

```

After running all the above commands you'll want to open config.ini with your favorite text editor. I personally use vi - 

```
vi config.ini
```

The file will look this this:

![Config.ini](https://i.imgur.com/Pq4JDkc.png)

Set 'market' to either ETH or BTC.

Set 'pt_Port' to the same port your ProfitTrailer is on. This is 8081 by default and can be found in application.properties as well.

Set pt_license to your ProfitTrailer license key. It is also found in application.properties.

Save the file.

The settings for config.ini trading values are outlined in the 'Trading Configuration' section.


#### Windows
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

Navigate to the location you unzipped Bearpuncer to and open config.ini with Notepad++ - if you don't have Notepad++ you can get it here: https://notepad-plus-plus.org/download/v7.5.6.html

The file will look this this:

![Config.ini](https://i.imgur.com/Pq4JDkc.png)

Set 'market' to either ETH or BTC.

Set 'pt_Port' to the same port your ProfitTrailer is on. This is 8081 by default and can be found in application.properties as well.

Set pt_license to your ProfitTrailer license key. It is also found in application.properties.

Save the file.

The settings for config.ini trading values are outlined in the 'Trading Configuration' section.

#### Mac OSX