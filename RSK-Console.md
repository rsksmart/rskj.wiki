There's a interactive console that allows you to send commands to a RSK Smart node, it's just a *node.js* application that can be downloaded from [here](https://github.com/rsksmart/utilities/tree/master/console).

## Pre-requisite
You should install:
| Dependency        | Link           | Details|
| ------------- |:-------------:|:-------------:|
|Node JS|[Node JS](https://nodejs.org/es/download/)| Runtime enviroment for JS|

Next step is, from the command line execute ````npm install```` to install dependencies.

## Run
From the command line, execute ````node console.js -server HOST:PORT```` (by default RSK node runs in port 4444).

If everything works as expected, the RSK command prompt will be displayed.
There are several commands to interact with the node. These are a couple of examples:

- ````web3.eth.blockNumber````: returns the local blockchain's best block number.

- ````web3.eth.getBalance(web3.eth.accounts[0])````: returns the account balance of the first account in the array.