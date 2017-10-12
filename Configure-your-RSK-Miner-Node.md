# Configure your RSK Miner Node.

First we need to install RSK Node.

Software requirement:
Install Java 8 JDK. (if you are using Windows remember that JAVA_HOME environment variable needs to be set.)

JDK is only required if you are compiling the fatJar. If not compiling, JRE is enough.

Alternative Install: [Solidity](http://solidity.readthedocs.io/en/develop/installing-solidity.html)

We can use any of the following methods to get RSK Node:

* [Using RskJ ubuntu package](https://github.com/rsksmart/rskj/wiki/Install-RskJ-and-join-the-RSK-Ginger-Testnet#using-rskj-ubuntu-package)

* [Using RskJ fatjar](https://github.com/rsksmart/rskj/wiki/Install-RskJ-and-join-the-RSK-Ginger-Testnet#using-rskj-fatjar) (or compiling it yourself).

* [Using AWS Marketplace AMI](https://github.com/rsksmart/rskj/wiki/Install-RskJ-and-join-the-RSK-Ginger-Testnet#using-aws-marketplace-ami)


If you followed the fatjar method, place your fatjar file in:
(Ubuntu PPA will place the file there automatically)
````bash
/usr/share/rsk/rsk.jar
````

Download RSK Config File:
(Ubuntu PPA will place the file there automatically)
````bash
sudo wget -O /etc/rsk/node.conf https://raw.githubusercontent.com/rsksmart/rskj/master/rskj-core/src/main/resources/config/rsk-sample.conf
````

#### Configure your RSK Node for mining:

Detailed information about how to create your own unique identifiers can be found [here](#https://github.com/rsksmart/rskj/wiki/Install-RskJ-and-join-the-RSK-Ginger-Testnet#using-rskj-fatjar)

Unique identifiers: privateKey, publicKey, address, nodeId, coinbase.

Replace the following constants in "/etc/rsk/node.conf":

```
blockchain.config.name = "regtest"
```

```
# Peer for server to listen for incoming connections
# 50505 for testnet
listen.port = 30305
```

```
# Network id
networkId = 34567
```

```
# the folder resources/genesis contains several versions of genesis configuration according to the network the peer will run on
genesis = rsk-dev.json
```

```
# hello phrase will be included in the hello message of the peer
hello.phrase = Dev
```

```
# miner options
miner {
    server.enabled = true
    client.enabled = false
}
```


Your configuration file should be now ready with your unique information for the RSK Node:
  * privateKey
  * publicKey
  * address
  * nodeId

And mining settings enabled.

Your node configuration file is set to "regtest" (will not be joining to RSK TestNet Network) and ready to start the service.

If you installed via Ubuntu PPA / AWS Marketplace

````bash
sudo service rsk start
````

If you installed using fatjar method:
````bash
java -Drsk.conf.file=/etc/rsk/node.conf -cp /usr/share/rsk/rsk.jar co.rsk.Start
````

## Example configurations

These can be added to the `rsk-sample.conf` sample configuration to turn your node into a miner instance.

### Miner with specific coinbase reward address

```hocon
# miner options
miner {
    server.enabled = true
    client.enabled = true
    minGasPrice = 0

    # these are values used by MinerServer to set the notify flag on/off
    gasUnitInDollars = 0.001
    minFeesNotifyInDollars = 30

    # this is a hex-encoded, 32-byte length address where the miner gets the reward
    coinbase.address = <ENCODED ADDRESS>
}
```

### Miner with coinbase secret

This configuration is usually used for testing, along with a local wallet hosted in the node. This is not recommended to be enabled in production since maintaining a wallet backed up and secure is a hard task.

```hocon
# miner options
miner {
    server.enabled = true
    client.enabled = true
    minGasPrice = 0

    # these are values used by MinerServer to set the notify flag on/off
    gasUnitInDollars = 0.001
    minFeesNotifyInDollars = 30
}

# this is a secret passphrase that is used to derive the address where the miner gets the reward.
# please note this is stored in a local wallet and not recommended for production.
coinbase.secret = <COINBASE_SECRET>
```