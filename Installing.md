First you have to clone dl-api repository.

`git clone https://github.com/doubleleft/dl-api.git`

Now choose the OS that are you using.

## OS X

### Installing API
1. `cd ./dl-api/api`
2. `sudo php composer.phar install`
3. Wait for dependencies installation.

### Installing Command-Line

1. `cd ./dl-api/commandline`
2. `sudo make`
3. Wait for dependencies installation.

### Possible problems during the installing

1. Do not have composer ? <br/>
`cd /usr/bin/` <br/>
`curl -sS https://getcomposer.org/installer | php -d detect_unicode=Off` <br/>


## Ubuntu



### Installing API
1. `cd ./dl-api/api`
2. `sudo composer.phar install`
3. Wait for dependencies installation.


### Installing Command-Line

1. `cd ./dl-api/commandline`
2. `sudo make`
3. Wait for dependencies installation.

### Possible problems during the installing

1. Do not have composer ? <br/>
`cd /usr/bin/` <br/>
`curl -sS https://getcomposer.org/installer | php` <br/>
2. Do not have PHP5 ? <br/>
`sudo apt-get install php5-cli` <br/>
3. Do not have EXT-CURL ? <br/>
`sudo apt-get install php5-curl` <br/>
4. Do not have NodeJS ? <br/>
`sudo apt-get update` <br/>
`sudo apt-get install -y python-software-properties python g++ make` <br/>
`sudo add-apt-repository ppa:chris-lea/node.js` <br/>
`sudo apt-get update` <br/>
`sudo apt-get install nodejs` <br/>
5. Do not have NPM ? <br/>
`sudo apt-get install npm` <br/>