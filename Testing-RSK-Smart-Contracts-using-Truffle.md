This page gives an introduction about how to create, debug, test and publish smart contacts on RSK using Truffle and TestRPC.

## Pre-requisites
You need to install:

 Tool           | Details|
:-------------:|-------------|
|[Truffle](https://github.com/trufflesuite/truffle)| Truffle is a framework that helps you write, test and deploy smart contracts. It is compatible with RSK Smart.|
|[TestRPC](https://github.com/ethereumjs/testrpc) |TestRPC is an in-memory blockchain that provides a fast alternative to test your contracts, since you don't have to wait for mining or get *Gas* to publish your contracts in real network.|

It is a good idea to first develop your smart contracts against TestRPC, then deploy and test them againt a local RSK network and finally publish them to the Testnet.


### Running TestRPC

Once TestRPC is installed in your local environment you can call it just typing:

```
testrpc
```

![img](img/testrpcrunning.png)

As soon as you run testrpc you can see a list of available accounts that are already created and ready to use, and also the port where TestRPC is running. The default port is *8545*.

We can interact with TestRPC using the RPC protocol or Web3 (this is the Ethereum compatible JavaScript API which implements the Generic JSON RPC spec, a list of the implemented methods can be found [here](https://github.com/ethereumjs/testrpc#implemented-methods)).

You can read step by step here how to connect Truffle to TestRPC, or see the explanation in this [video](https://www.youtube.com/watch?v=c2G1aXxN3fg).


## Starting Truffle

We will use some basic truffle commands:

```javascript
truffle init
truffle compile
truffle test
truffle migrate
```

## Init a new Truffle project

Open a console an run:
```javascript
truffle init
```

This command will create a new Truffle project, basically a set of sample files organized in folders ready to use, it also includes unit tests.

### Verifying Truffle configuration

We've mentioned early that Truffle can interact with any software that implements the RPC protocol, now we want to connect it to TestRPC, the only thing we have to configure is the port (since we are running both in our local environment) there's a file in the project root directory called *truffle.js* that look like this:

````javascript
module.exports = {
  networks: {
    development: {
      host: "localhost",
      port: 8545,
      network_id: "*" // Match any network id
    }
  }
};
````

check the *port* property this must match TestRPC port, in most cases it is 8545.

Now we are ready to test our project.

## Truffle project

As we've mentioned when we ran `truffle init`  a new Truffle project was created, taking a look to the directory we see the *truffle.js* file that we've seen before and also 3 additional folders:

* contracts: inside this folder there are sample contracts created by the `truffle init` commad, we will add our own contracts here.
* migrations: inside this folder there's a special contract that publish the contracts.
* test: here, there are the unit tests for the contracts

and the *truffle.js* file.



### Playing around
A good start point is analyze the sample code, so first let's compile it.

`truffle compile` 

When we run this command Truffle calls Solc compiler and compiles all the *.sol* files inside the *contracts* directory.

After compiling our *Solidity* code becomes *bytecode* and a .json file is created for each contract inside a new directory called *build*.

There's a *migrations* contract that in charge of publishing our contracts in the blockchain.
The most important contract in the default proyect created by Truffle is called *MetaCoin*, so examine the *build* directory and open the *MetaCoin* file.
This is just a .json file with the interface of our contract (the complete set of operations and properties of our contract) and the bytecodes that is 'runnable' part.

### Running tests

The next command we will try is ````truffle test```` to run the unit tests that we already have, at this part Truffle will call our blockchain client, in this case TestRPC, so keep this in mind, unit tests call a lot of methods in different ways in our contracts. 
Never run tests agains a "real" blockchain or it can take hours and costs you money.


`truffle test`

![img](img/truffle%20test.png)

As you can see Truffle shows us the results of all the ran tests and their expectations.

We've seen the basics of Truffle using the code provided in the sample project, but let's get a step further and create our own contract.

## Creating our first Smart Contract

We're going to create our first smart contract, a very simple one but that will give us the basic undestanding of the development flow using Truffle against TestRPC.

First go to [https://remix.ethereum.org/](https://remix.ethereum.org/) and write the next code

````
pragma solidity ^0.4.4;

contract HelloWorld {

	function HelloWorld() {
		
	}
}
````

![img](img/helloworld.png)

Press the *Compile* tab, the in-browser editor automatically compiles the code you write and in this tab, pressing the *Details* button you can see the resulting bytecode, interface and Web3 deploy.

Ok, that is good, now let try to use Truffle, so create a new file inside the *contracts* folder created in previous steps, call it *HelloWorld.sol* and copy the code.

As we've mentioned early there's a special contract in Truffle that publishes your contracts, and we need to instruct this contract to include our new contract in the deploy process. This is done by modifying *2_deploy_contracts.js* file located in the *migrations* directory.

*2_deploy_contracts.js* should look like this after the modifications (for more details about Truffle migrations take a look [here](https://truffle.readthedocs.io/en/latest/getting_started/migrations/):

```` javascript
var ConvertLib = artifacts.require("./ConvertLib.sol");
var MetaCoin = artifacts.require("./MetaCoin.sol");
var HelloWorld = artifacts.require("./HelloWorld.sol");

module.exports = function(deployer) {
  deployer.deploy(ConvertLib);
  deployer.link(ConvertLib, MetaCoin);
  deployer.deploy(MetaCoin);
  deployer.deploy(HelloWorld);
};
````

Now we have a new contract, and also Truffle connected to TestRPC, we are ready to deploy the HelloWorld contract.
We don't need the old contracts to be deployed since this can get more time and can be confusing, so let's comment some code out in the *2_deploy_contracts.js* file, until it looks like this:

```` javascript
//var ConvertLib = artifacts.require("./ConvertLib.sol");
//var MetaCoin = artifacts.require("./MetaCoin.sol");
var HelloWorld = artifacts.require("./HelloWorld.sol");

module.exports = function(deployer) {
//  deployer.deploy(ConvertLib);
//  deployer.link(ConvertLib, MetaCoin);
//  deployer.deploy(MetaCoin);
  deployer.deploy(HelloWorld);
};
````

Ok, we are ready, let go to the command line in the root directory of the Truffle proyect and type:

````truffle compile````

and 

````truffle migrate````

![img](img/trufflemigrate.png)

Now our contract is in the blockchain (in this case it's inmediatly publish since TestRPC is slightly different) so, how can we do *something* with the contract?

Ok, first at all, our contract is in a transaction within a block in the blockchain, and has a unique address, if you notice when we ran ````truffle migrate```` Truffle showed the address for the contract at the right of the contract's name, in my case it is *0x63d5445bd7f8ab93bfe2cfd906b2d8c09751da08* it's very important to remember this address though we can retrive the value again.

## Truffle console

In order to use or verify our contract we need to interact with the node itself, Truffle give us the posiblity of sending Web3 commands to the node, just type:

` truffle console `

![img](img/truffleconsole.png)

now we can send commands, first let's get the number of the last block:

```` web.eth.blockNumber ````

A number is returned, that's ok.

As you may notice the command has the word *eth* that's because by design RSK Smart is compatible with all the Ethereum commands.

Now we will verify how our contract looks in the blockchain, we can retrieve a reference to our contract using its name, try this in the Truffle console:

```` javascript
var hello = HelloWorld.deployed();
hello;
````

You should get a *undefined* value, that's because every action in the blockchain takes time, so *almost* all the command return a promise not a value, so let's change the code like this:

```` javascript
HelloWorld.deployed().then(
  function(instance){
    hello = instance;
 }
);

hello;
````
now we get something like this:

![img](img/helloworlddeployed.png)

This is all the information of our contract including the address.
We can also get the address doing that:
```` javascript
hello.address
````

ok, this is basic, let's create a new contract a little more funny:


````
pragma solidity ^0.4.4;

contract StoreSomeData {
    // the current state of the contract is represented
    // for the value of all it data members in a given time
    uint storedData;

    // allows to set a value
    function set(uint i) {
        storedData = i;
    }

    // returns the current value
    function get() constant returns (uint) {
        return storedData;
    }
}
````

Again, create a file (you can do it directly from Truffle console typing ```` truffle create contract StoreSomeData ````) open in a text editor and modify the *2_deploy_contracts.js* file.
 Then you're ready to migrate.

```` javascript
var StoreSomeData = artifacts.require("./StoreSomeData.sol");

module.exports = function(deployer) {
  deployer.deploy(StoreSomeData);
};
````
(I've removed the unused code)

```` truffle migrate ````

Note that the migration command also compiles the code, so we don't need to compile in this case.

This contract is quite simple but allows anybody (without preventing anything) to set the state of the contract or get it, an important concept: every time we change the state of the contract it is stored forever in the blockchain, with any change a new "copy" of the contract is created as a new transaction, don't get confused with the unique address of the contract itself (the code) and the state.
In this case the *unit* variable that represents the state is private (if we don't specify the *public* access modifier the default is private) so the only way to get its value is calling the *get* method.

#### Getting the contract address
We've seen that we can get the contract address calling its deployed reference, there's an alternative, if we go to the *build/contracts* folder and open the *StoreSomeData.json* in the property address inside the networks array (the first element in this case) we can find the address for this contract in this particular blockchain we've just deployed.

Now we have our contract deployed, let's interact with it.

### Calling our contract

Like we did before, the first step to interact with our contract is getting a reference, in the Truffle console write:

```` javascript
var store = null;
StoreSomeData.deployed().then(function(instance){store = instance;});
````

And if we type ```` store; ```` we get the contract information.

### Querying the contract state

We have a reference to our contract in the *store* variable, if we want know the current value just type:

```` javascript 
store.get();
````

you should get something like:

````
{ [String: '0'] s: 1, e: 0, c: [ 0 ] }
````

Now we will try changing this value:

```` javascript
store.set(123).then(console.log);
````

````
{
	tx : '0x42bf0f200d157ea1e72163b4d28bde0db4a0b24fdc4395b31a80d73a6660caf7',
	receipt : {
		transactionHash : '0x42bf0f200d157ea1e72163b4d28bde0db4a0b24fdc4395b31a80d73a6660caf7',
		transactionIndex : 0,
		blockHash : '0xe93f01bcfabb27071454174edea00e444c78117ee2357f97d88de8bed5f2775e',
		blockNumber : 5,
		gasUsed : 41605,
		cumulativeGasUsed : 41605,
		contractAddress : null,
		logs : []
	},
	logs : []
}
````

Ok, let examine what we see here, first we call the *set* operation of our contract, and this is a asynchronous operation so we get a promise and we pass *console.log* as a parameter, and the result is dumped in the console when the promise is solved.

Remember that despite the fact that the result is almost instantly, we've just sent a transaction. Then, this transaction became part of a new block in the blockchain (that was fast because we are in TestRPC).
But let's get some time to analyze the result.

- tx: the number of the transaction create to store our operation
- transactionHash: the unique SHA256 hash of the transaction
- blockHash: the block hash calculated by the miner
- blockNumber: the number of the block of our transaction is part
- gasUsed: the cost in gas of our transaction

We can verify again the block number:

```` web3.eth.blockNumber ````

And should match with the last block created. 

### Verifying new contract state

```` javascript
store.get();

{ [String: '123'] s: 1, e: 2, c: [ 123 ] }
````

The new contract state is *123*.

### Going forward

We're going to create a new contract with some more advanced features.
First close and open TestRPC so we can start over again with an empty blockchain and avoid potential confusion.

Before continue we're going to try some new commands in the Truffle console to improve the understanting of what is happening:

```` javascript
web.eth.accounts

[ '0xe9862660a454d6d4a93b5a32baf1c7d6f1173984',
  '0x929b906e670f8b903ac4e98ae0c93cb35d394b32',
  '0x8f4ed2f2b140fa4892ad3d2e8f2f9f20fc3930e3',
  '0xc259b16a9597c77a1c7d0a51f401f642a22f3913',
  '0x5bf4673550cab645e2ad5bcdabd08509c8e8a143',
  '0x6e241779eee9a277828a3e7e280c15bbb7b96e4b',
  '0x01d36f07737cd7805128c975f8e5d4fae89f688d',
  '0xbaf4bbe16ff9863b67312ce9cc29454faae4b220',
  '0x34e10bba56850ce05b4fc7fb8fff22943dda2176',
  '0xb795fd617a22d3c563183c4739a1f55674210b04' ]
````

This command show us the current list of account since all the information in the blockchain is public, we will execute some other commands:

```` javascript
 web3.eth.getBalance(web3.eth.accounts[0])
{ [String: '100000000000000000000'] s: 1, e: 20, c: [ 1000000 ] }
````

```` web3.eth.getBalance ```` allows us to get the current balance of the given account.


## Connecting Truffle to RSK node

If you don't have a RSK node running you can read [this section to know how](https://github.com/rsksmart/rskj/wiki/Compile-and-run-a-RSK-node-locally).

### Configure Truffle to conect to RSK Node

We've talked before about Truffle configuration and *truffle.js*, it's time to modify this configuration file to interact with our RSK node. Open the file and change the default port to 4444 (this is the RSK node default port)

```` javascript
module.exports = {
  networks: {
    development: {
      host: "localhost",
      port: 4444,
      network_id: "*" // Match any network id
    }
  }
};
````

Go to the command line and call Truffle console by typing ` truffle console `.

We are now connected to RSK node, let's try something easy, get the last block number

```` javascript
web3.eth.blockNumber

70
````
If everything is ok, you will get a number as response (70 in my case) this is the real last block number in the RSK Smart Testnet. We know the number but more important: we know that Truffle is configured correctly and is interacting with our local node through RPC.

## Check our account

So far we didn't care too much about Gas or Bitcoins or anything like that, because in TestRPC we always had a new account with a big balance. Now we are a new client in the RSK Network depending if you we are working in a local network or over the Testnet we may not have a positive balance, but let's find this out.


```` javascript
var myAccount = web3.eth.coinbase;
myAccount;
'0x28fdc38c327f4a3bbdf9501fd3a01ac7228c7af7'
````

The command `web3.eth.coinbase` gives us the address of our current account, now let's get the balance:

```` javascript
web3.eth.getBalance(myAccount);
{ [String: '0'] s: 1, e: 0, c: [ 0 ] }
````

you can also get the balance in Ether:

````javascript
web3.eth.toWei(web3.eth.getBalance(myAccount), 'ether');
000000000.0
````

If you don't have funds (you're in the Testnet for instance) you can get Bitcoins in two ways:

- Mining some blocks
- Getting from a faucet

Of course we could mine some blocks but it may take some time, so let's go to the easy way.

### Using a faucet to get some Bitcoins

There's a special URL intended to give you free Bitcoins to spend in the Testnet. Copy your account address and go to:

[http://faucet.rsk.co/](http://faucet.rsk.co/)

![img](img/faucet1.png)

Enter your address and redeem free Bitcoins:

![img](img/faucet2.png)


After a moment you should have some free credit to start publishing contracts.

````javascript
web3.eth.toWei(web3.eth.getBalance(myAccount), 'ether');
web3.eth.toWei(web3.eth.getBalance(web3.eth.coinbase), 'ether');
````

### Checking node for running correctly

We have another tool to verify if the miners are running properly, it's located at utilities/rpc-test , go to the directory and type:

```` javascript
npm install
````

then

```` javascript
node sync3nodes.js
````
![img](img/3nodessync.png)

As you can see the three nodes have the same blockNumber, so there are synced correctly.

## Checking whose mined blocks

And there's another tool to check mined blocks and miners.

```` javascript
 node .\analyzebc.js localhost:4444 400-450
`````

last two numbers (400-450) are the range of blocks to be scanned.

![img](img/verifyingminers.png)


## Publishing a contract

We're going to repeat the same steps we did when we deployed in TestRPC but now in a real network, at this point Truffle is connected to one of the nodes.
We can also use the [Explorer app](https://github.com/rsksmart/utilities/tree/master/explorer) to check the status of our network.

If everything looks fine, we can try to publish a simple contract right now.

## Checking Truffle configuration
By default the miner1 account does not have funds, we need to specify the account to be used by Truffle when deploying contracts, open the *truffle.js* and set *gas* and *from* values. For gas you just need to set the value to something meanful, like 2500000. In *from* you need to specify your account address, the easier way to get this value is using the [Explorer app](https://github.com/rsksmart/utilities/tree/master/explorer).

````javascript
module.exports = {
	networks : {
		development : {
			gas : 2500000,
			from : "0xcd2a3d9f938e13cd947ec05abc5fe734df8dd826",
			host : "localhost",
			port : 4444,
			network_id : "*" // Match any network id
		}
	}
};
````

Now just migrate the current contract we've been working so far:

````javascript
truffle migrate
````

![img](img/trufflemigratersk.png)

Congratulations, you've deployed your first contract into a RSK network!

## Interacting with the contract

The most important information about the contract is the address, you can see the address in the *youContractName.json* within the *build/contracts* directory

And of course, we can interact with our contract and change it's state just like we did before.

````javascript
var store = null;
StoreSomeData.deployed().then(function(instance){store = instance;});
````
with the instance referece just call it:

```` javascript 
store.get();
````
and change the state:

```` javascript
store.set(123).then(console.log);
````

````
{ tx: '0x3809925e7927c4a7a135e2ba4009a66f39942e3182fc313c1bdcde5f3149005a',
  receipt:
   { transactionHash: '0x3809925e7927c4a7a135e2ba4009a66f39942e3182fc313c1bdcde5f3149005a',
     transactionIndex: 0,
     blockHash: '0xa2f204cc944ae19c30f53e2813f65b66f2af8d27d6200584dac9c1b7b446feaf',
     blockNumber: 1023,
     cumulativeGasUsed: 41605,
     gasUsed: 41605,
     contractAddress: null,
     logs: [],
     from: '0xcd2a3d9f938e13cd947ec05abc7fe734df8dd826',
     to: '0x83c5541a6c8d2dbad642f385d8d06ca9b6c731ee',
     root: '0x7433494a8ef15f786cdd93b83d4468582f83442c5d366b0e52b372bf19b98a16' },
  logs: [] }
````
  

After some time (because a new block must be created and the confirmed) we can query again:

```` javascript 
store.get();
````
We can also look at the same details using the [Montor tool](https://github.com/rsksmart/rskj/wiki/RSK-Smart-monitor-app).


Now we know the basics on how to interact with RSK nodes using Truffle let's jump to the [Smart Contracts tutorial](/Creating-Smart-Contracts-in-RSK).



The articles below give more information about Solidity and Smart Contracts:
* https://medium.com/zeppelin-blog/the-hitchhikers-guide-to-smart-contracts-in-ethereum-848f08001f05
* http://candidtim.github.io/ethereum/2016/03/24/ethereum-quick-start.html
* https://ethereum.gitbooks.io/frontier-guide/content/writing_contract.html

