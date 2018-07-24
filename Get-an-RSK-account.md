In this article there are explained some ways to get an RSK address:
* [Using MyCrypto](#using-mycrypto)
* [Using Jaxx](#using-jaxx)
* [Using the node (GenNodeKeyId)](#using-the-node)
* [Using RPC](#using-rpc) **(only for testing purposes)**

After getting your account maybe you want to [add it to your node](Adding-your-wallets-or-accounts-to-the-node) **for testing purposes**.

## Using Jaxx
[Jaxx](https://jaxx.io/) is a wallet that supports RSK and many other cryptocurrencies. 

### If you don't have Jaxx:

1. [Download the app](https://jaxx.io/downloads.html) on any device.
2. If you already have an account, you can just pair/restore it with the recovery phrase. Otherwise create a new account (express or custom) and remember to write down your recovery phrase and keep it safe!
3. Choose RSK MainNet and/or RSK TestNet options.
4. Follow the instructions.

 
### If you already have Jaxx:
You can just add RSK MainNet and/or RSK TestNet options using the wallets menu.

## Using MyCrypto
[MyCrypto](https://mycrypto.com) is a multi-network wallet that provides many features to manage your accounts.

These are the steps to create a 'paper wallet'. 
To do so you need to install MyCrypto desktop:

1. Open MyCrypto desktop app
2. Click _Create new wallet_ tab
3. Select _Create New Wallet_ option
4. Choose between keystore file or mnemonic phrase
5. Ready! Use your wallet to send SBTC!

Important: generated keystore file or mnemonic phrase is network agnostic, but the address displayed on the paper wallet is not. To get the right RSK address select the RSK MainNet or TestNet network.

> Paper wallet address generated from keystore is wrongly checksummed. 

More information about **MyCrypto & RSK** [here](RSK-with-MyCrypto).

## Using the node
To use this option, you need the Fat JAR or Uber JAR. It can be [downloaded](https://github.com/rsksmart/rskj/releases) or compiled (in a [reproducible way](https://github.com/rsksmart/rskj/wiki/Reproducible-Build) or [not](https://github.com/rsksmart/rskj/wiki/Compile-and-run-a-RSK-node-locally)).
You also need [Java 8 JDK](https://www.java.com/es/download/).
Then, type this command on terminal: 
```bash
$ java -cp <PATH-TO-THE-RSKJ-FATJAR> co.rsk.GenNodeKeyId
```
- Replace `<PATH-TO-THE-RSKJ-FATJAR>` with your path to the jar file. As an example: `C:/RskjCode/rskj-core-0.4.4-BAMBOO-all.jar`

It creates an unique identifier for the node and generates a valid key to be used.

## Using RPC
With this approach, method `personal.newAccount` will be used.

> :exclamation: It's NOT recommended to use RPC personal 
> module on MainNet. Use it only for testing purposes (on TestNet or RegTest).

Be sure your node has enabled personal module [in the config file](https://github.com/rsksmart/rskj/wiki/Configuration-file-reference#rpc).
There are two simple ways to call RPC methods:

### Using RSK console
There's a interactive console that allows you to send commands to an RSK node, it's just a _node.js_ application that can be downloaded from [here](https://github.com/rsksmart/utilities/tree/master/console).

From the command line, execute `node console.js -server HOST:PORT`.
If everything worked as expected, you should see the RSK command prompt displayed.
Run this command with a passphrase that you choose as parameter:
```
RSK > web3.personal.newAccount("passphrase")
```

> :exclamation: Don't forget this passphrase!

This command generates a new private key and stores it in the key store directory. The key file is encrypted with the given passphrase. 
Finally, it returns the address of the new account.

You can fetch the existing accounts by running any of this two commands:

```
RSK > web3.personal.listAccounts

RSK > web3.eth.accounts
```

Now, you get an RSK account ready to be used!

### Using JSON RPC
JSON-RPC is a remote procedure call protocol encoded in JSON.
We are going to use _curl_ to send the HTTP requests. You can use any other tools, like [Postman](https://www.getpostman.com/).

Run this command with the passphrase you chose before as parameter and replace with your node URL (used `http://localhost:4444` as an example):
```
curl -X POST --data '{"jsonrpc":"2.0","method":"personal_newAccount","params":["password"],"id":1}' --header "Content-Type:application/json" http://localhost:4444
```
This command generates a new private key and stores it in the key store directory. The key file is encrypted with the given passphrase.
It returns the address of the new account. As an example:
```
{"jsonrpc":"2.0","id":1,"result":"0x66248b177197a75501eb999356f811aabd37f38f"}
```

You can fetch the existing accounts by running any of this two commands:
```
curl -X POST --data '{"jsonrpc":"2.0","method":"eth_accounts","params":[],"id":1}' --header "Content-Type:application/json" http://localhost:4444

curl -X POST --data '{"jsonrpc":"2.0","method":"personal_listAccounts","params":[],"id":1}' --header "Content-Type:application/json" http://localhost:4444
```

