Welcome to the bitcanna-cli-to-web wiki!

* Installation

 1. [Turn off bitcanna](#turn-off-bitcanna "Turn off bitcanna")
 2. [Edit bitcanna.conf](#edit-bitcanna-conf "Edit bitcanna.conf")
 3. [Download this repository](#download-this-repository "Download this repository")
 4. [Install npm repositories](#install-npm-repositories "Install npm repositories")
 5. Run bitcanna-web

### Turn off bitcanna

For VPS:
`killall bitcannad `

On PC:
Close bitcanna-qt

### Edit bitcanna.conf

Open your bitcoin.con file (same place as wallet.dat)
Add this:

    server=1
    rest=1

Restart bitcannad or bitcanna-qt