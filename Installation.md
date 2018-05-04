# Welcome to Bearpuncher Trading!
Bearpunch Trader is a buy addon for the popular ProfitTrailer bot.

## Automatic Installation
If you're running Ubuntu, Windows, or Mac OSX you can simply use our installation script to automatically set everything up for you. You will however need the following information during the install:

* Your ProfitTrailer license (example: 1ba44ef1f2a66ce4d00582f4139bc1e4)
* Your trading enabled API key and API secret

You can download the script from [script link here]

### Manual Installation
If you run an unsupported Linux distribution or would rather manually install you will need to download BPT from [download zip file].

#### Linux
We assume you already have all ProfitTrailer dependencies installed! If you do not please navigate to the PT wiki and install it first.

In Terminal run the following commands in the order listed-

```
sudo wget http://prdownloads.sourceforge.net/ta-lib/ta-lib-0.4.0-src.tar.gz

tar -zxvf ta-lib-0.4.0-src.tar.gz

sudo rm ta-lib-0.4.0-src.tar.gz

cd ta-lib

./configure --prefix=/usr

make

sudo make install

sudo apt-get install python3-pip

sudo -H pip3 install pandas

sudo -H pip3 install Ta-LIB

sudo -H pip3 install python-binance

sudo wget [URL to our repo]

cd [our repo folder name]
```

After running all the above commands you'll want to open config.ini with your favorite text editor. I personally use vi - 

```
vi config.ini
```

In the file enter your API key after 'pubkey = ' and API Secret after 'privkey = '
These keys MUST be enabled for trading. They should be the same keys you find in the ProfitTrailer application.properties file under trading_api_key and trading_api_secret.

Set 'market' to either ETH or BTC.

Set 'PT_Port' to the same port your ProfitTrailer is on. This is 8081 by default and can be found in application.properties as well.

Set pt_license to your ProfitTrailer license key. It is also found in application.properties.

Save the file.

The settings for config.ini trading values are outlined in the 'Trading Configuration' section.


#### Windows
Unzip the file to your preferred location.

Navigate to the location you unzipped to and open config.ini with Notepad++ - if you don't have Notepad++ you can get it here: https://notepad-plus-plus.org/download/v7.5.6.html

#### Mac OSX