# RSK Console

There's a interactive console that allows you to be able to send commands to RSK Smart node, it's just a *node.js* application that can be downloaded from [here](https://github.com/rootstock/utilities/tree/master/console)

## Install NodeJS and NPM
From the command line, execute ````npm install```` to install dependencies.

## RUN
From the command line, execute ````node console.js -server HOST:PORT```` (by default RSK node runs in port 4444)

If everything works as expected, the RSK command prompt will be displayed.
There are several commands to interact with the node. These are a couple of examples:

````web3.eth.blockNumber````: returns the local blockchain's best block number.
````web3.eth.getBalance()````: returns the account balance