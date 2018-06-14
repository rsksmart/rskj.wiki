> :exclamation: It's only recommended for testing purposes	

Maybe you have wallets and you want to start your node and work with your own accounts. You can add accounts to the node changing the `wallet` section in the `config` file in this way:
```javascript
 wallet { 
    enabled = true,
    accounts = [
        {
            "publicKey" : "YOUR_WALLET_PUBLIC_KEY",
            "privateKey" : "YOUR_WALLET_PRIVATE_KEY"
        }
    ]
 }
``` 

Another option is to create a new account (or wallet) on the node. You can do this by connecting the [RSK Console](RSK-Console) to the node and using the command:
```javascript
 web3.personal.newAccount('password')
```
Where `password` is a secret word that you choose.
It will create and add a new account to your node's accounts.

> Note: you need to enable the [rpc personal module](Configuration-file-reference#rpc) into `modules` section in the `config` file to use this command, by adding:
```javascript
    {
        name: "personal",
        version: "1.0",
        enabled: "true"
    }
```
Another option using [rpc personal module](Configuration-file-reference#rpc) and [RSK Console](RSK-Console) is to import your account with this method:
```
web3.personal.importRawKey(privateKey)
```
replacing `privateKey` with your account's private key.