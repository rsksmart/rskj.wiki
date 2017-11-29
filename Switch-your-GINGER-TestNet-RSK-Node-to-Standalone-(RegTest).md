## Switch your GINGER TestNet RSK Node to Standalone (RegTest)
*** Preserve DATABASE content.

## Update node.conf file settings

### Replace constants

Replace the following constants in `/etc/rsk/node.conf`:


```
blockchain.config.name = "regtest"
```
Turn OFF Peer Discovery:
```
peer {

    discovery = {

        # if peer discovery is off
        # the peer window will show
        # only what retrieved by active
        # peer [true/false]
        enabled = false
```

Remove TestNet Bootstraps (just in case):
```
        # List of the peers to start
        # the search of the online peers
        # values: [ip:port]
        ip.list = [
        ]
```
Remove Trusted Peers  (just in case): 
```
    # Boot node list
    # Use to connect to specific nodes
    active = [
    ]
```
Change Listen Port: 
```
    # Peer for server to listen for incoming connections
    # 50505 for testnet
    listen.port = 50501
```
Change Network ID:
```
    # Network id
    networkId = 7771
```
Reset Database FALSE:

```
database {
    # place to save physical storage files
    dir = /var/lib/rsk/database

    # every time the application starts the existing database will be destroyed and all the data will be downloaded from peers again
    # having this set on true does NOT mean that the block chain will start from the last point
    # [true/false]
    reset = false
}
```

```
# hello phrase will be included in the hello message of the peer
hello.phrase = RegTest
```

#### Add miner options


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