# Starting with RSK Smart

This introduction is intented to guide you through the process needed to create, publish and verify your first contract in RSK Smart network.
We will start with the basics on how to install tools and the different options you have to develop your contracts, if you already know that you can just jump directly to the [Smart Conracts part](/smartcontracts.md).

## Writting contracts

Smart contracts for RSK Smart are written using Solidity (a Javascript like programming language), and are full compatible with Ethereum Smart Contracts, so you can migrate your existing Ethereum Smart Contract to RSK Smart without changes.
If you are new to Solidity you can find a good intrduction [here](https://solidity.readthedocs.io), we will play a little around with some code examples but it is not the intent of this document to teach Solidity in deep.

### Editor and compiler

You can create your contracts using any text editor but it is a good idea to use some more advanced tool, here's a list of some of them

- Atom
- Microsoft Visual Studio 
- IntelliJ IDEA
- Visual Studio Code
- Vim 

You can find a more complete list [here](https://solidity.readthedocs.io/en/develop/)

## Online in-browser compiler

There is an online editor/compiler for Solidity that can be very useful for beginners or if you don't want to install any additional tool, this can be found [here](https://remix.ethereum.org/)

![img](/img/soliditybrowser.png)
 
With the online editor you can write and verify the syntax, compile and see the resulting code, it's a very good tool for learning Solidity.


## Installing RSK node locally

In order to publish contracts you need a RSK Smart node running locally, you can create a local network (with 3 local nodes without any external connection) or conect to the RSK Testnet o the RSK production network.
You can find the details on how to do that [here](/runningnode.md).


After the node is running in your local machine (as a local network, connected to the testnet or production) you are ready to create and publish your first contract.


### Truffle framework

There's a open source tool called Truffle that is very powerful since allows you to connect to your local RSK Smart node and call the compiler, run unit tests and publish your contracts in a very easy way.
We have a detailed reference on how to develop your contracts using Truffle [here](/truffle.md).


## Publishing your contracts using RSK Console

If you don't want to use Truffle you can create your contracts with any text editor (or the online editor) compile and publish directly to the RSK Smart network using the [RSK Console](/console.md).

## Using RPC calls

The last option to develop your contracts is using the standard RPC protocol (full compatible with Ethereum) with any rool you want like cURL, [Postman](https://www.getpostman.com/) or Fiddler if you are using Windows.
For a detailed introduction on how to deploy contracts using RPC calls [go here](/rpc.md).


