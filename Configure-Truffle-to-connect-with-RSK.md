*For this module, it is supposed that you have an RSK node running. If not, you can read [this section to install one](https://github.com/rsksmart/rskj/wiki/Install-RskJ-and-join-the-RSK-Bamboo-Mainnet-Beta).*

Open the _truffle.js_ file and change the default port to **4444** (this is the default port for RSK):

```javascript=
module.exports = {
  networks: {
    rsk: {
      host: "localhost",
      port: 4444,
      network_id: "*" // Match any network id
    }
  }
};
```
> Note: replace 'localhost' with your IP if necessary. 

Go to the command terminal and open Truffle console by typing:

```shell
truffle console --network rsk
```

Try to interact with the node:

```shell
truffle(RSK)> web3.eth.blockNumber
```
It should return a number (the last block in your node).

You are now connected to your RSK node. 



> - For further information about DApps and deploying smart contracts in RSK go [here](https://github.com/rsksmart/tutorials/wiki/Module-0-%E2%80%93-A-little-about-DApps-and-Smart-Contracts-(10-minutes)).
> - Truffle documentation [here](http://truffleframework.com/docs/).