Welcome to the bitcanna-cli-to-web wiki!

* Installation

 1. [Turn off bitcanna](#turn-off-bitcanna "Turn off bitcanna")
 2. [Edit bitcanna conf](#edit-bitcanna-conf "Edit bitcanna conf")
 3. [Download this repository](#download-this-repository "Download this repository")
 4. [Install npm repositories](#install-npm-repositories "Install npm repositories")
 5. [Edit bitcanna web conf](#edit-bitcanna-web-conf "Edit bitcanna web conf")
 6. [Run bitcanna-web](#run-bitcanna-web "Run bitcanna-web")

### Turn off bitcanna

For VPS:
`killall bitcannad `

On PC:
Close bitcanna-qt

### Edit bitcanna conf

Open your bitcoin.con file (same place as wallet.dat)
Add this:

    server=1
    rest=1

Restart bitcannad or bitcanna-qt

### Download this repository

`git clone https://github.com/BitCannaCommunity/bitcanna-cli-to-web.git`

### Install npm repositories

    cd bitcanna-cli-to-web
    npm i

### Edit bitcanna web conf

`nano config.json`

Add your configuration, here is an example:  

    { 
             "user":"admin", 
             "pass":"password", 
             "ip":"false",  // You can put your ip to black other ip access
             "secretSession":"a8nEMTTVXwN76eHc", // random value
             "rpcHost":"localhost",
             "rpcPort":"9888",
             "rpcUser":"bitcannarpc",
             "rpcPass":"*****************" // Can be find in bitcanna.conf
    }

### Run bitcanna-web

`npm start`

To run the script in daemon mode, install [forever](https://www.npmjs.com/package/forever) and run the app like this:
`forever start app.js`

Go on your ip server on port 8000