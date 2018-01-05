## Download RSK sample file

Note: Some installations will place the file there automatically.

````bash
sudo wget -O /etc/rsk/node.conf https://raw.githubusercontent.com/rsksmart/rskj/master/rskj-core/src/main/resources/config/rsk-sample.conf
````

## Update sample file settings

### Replace constants

Note: Regtest configuration for mining will be explained below. Instructions for testnet and mainnet will be coming soon.

Detailed information about how to create your own unique identifiers can be found [here](https://github.com/rsksmart/rskj/wiki/Install-RskJ-and-join-the-RSK-Bamboo-Mainnet-Beta#using-rskj-fatjar).
Once created, replace them (`privateKey`, `publicKey`, `address`, `nodeId`, `coinbase`) in `/etc/rsk/node.conf` file.

Replace the following constants in `/etc/rsk/node.conf`:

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

### Add miner options

These can be added to the `rsk-sample.conf` sample configuration to turn your node into a miner instance.

#### Miner with specific coinbase reward address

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
    reward.address = <ENCODED_ADDRESS>
}
```

#### Miner with coinbase secret

This configuration is usually used for testing, along with a local wallet hosted in the node. This is not recommended to be enabled in production.

```hocon
# miner options
miner {
    server.enabled = true
    client.enabled = true
    minGasPrice = 0

    # these are values used by MinerServer to set the notify flag on/off
    gasUnitInDollars = 0.001
    minFeesNotifyInDollars = 30

    # this is a secret passphrase that is used to derive the address where the miner gets the reward.
    # please note this is stored in a local wallet and not recommended for production.
    coinbase.secret = <COINBASE_SECRET>
}
```


Your node configuration file is set to "regtest" (will not be joining to RSK TestNet Network) and ready to start the service.