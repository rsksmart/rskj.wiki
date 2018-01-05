## Switch your MainNet RSK Node to TestNet

To run your node against TestNet instead of MainNet you just need to update your node.conf file and you are ready to go.


## Update node.conf file settings

Replace your local `/etc/rsk/node.conf` with the contents of [this config for the TestNet](https://github.com/rsksmart/artifacts/blob/master/rskj-ubuntu-installer/config/testnet.conf).

Once you have your new content, recall to define your user-defined values. [see here for more information about it](https://github.com/rsksmart/rskj/wiki/how-to-set-node-specific-configurations).

The provided testnet.conf changes the following aspects of the config file:

* the blockchain name:
```
blockchain.config.name = "testnet"
```
* the bootstrap list:
```
ip.list = [
    "bootstrap01.testnet.rsk.co:50505",
    "bootstrap02.testnet.rsk.co:50505",
    "bootstrap03.testnet.rsk.co:50505",
    "bootstrap04.testnet.rsk.co:50505",
    "bootstrap05.testnet.rsk.co:50505",
    "bootstrap06.testnet.rsk.co:50505"
]
```
* the listening port:
```
listen.port = 50505
```
* the network id:
```
networkId = 779
```
* the database path:
```
dir = /var/lib/rsk/database/testnet
```

among other minor changes.