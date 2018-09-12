### Summary
This document explains how to try the 2-way peg mechanism using your RSK node and a command line.

- [General requirements](#general-requirements)
- [Lock: From BTC to SBTC](#from-btc-to-sbtc)
- [Release: From SBTC to BTC](#from-sbtc-to-btc)

## General Requirements
- You need to be in full control of your BTC private key.
 - You need a BTC Wallet properly configured using the previously mentioned private key.
 - _[Only for release process]_ You need an RSK node up and running, with the RPC interface enabled with the personal and eth modules enabled ([how do I run an RSK Node?](https://github.com/rsksmart/rskj/wiki/Install-RskJ-and-join-the-RSK-Orchid-Mainnet-Beta)).

 
## From BTC to SBTC
:exclamation: **Before start:** read [lock requirements](BTC-SBTC-conversion#locking-from-btc-to-sbtc)
 
 1. With your whitelisted Bitcoin address, send a BTC transaction to the RSK Federation Address. 
 2. Using your preferred BTC block explorer (i.e. [Blocktrail](https://www.blocktrail.com/BTC)) follow your transaction and wait the stipulated time.
 3. Convert the private key to RSK format using [https://utils.rsk.co](https://utils.rsk.co) (this can be run [offline](https://github.com/rsksmart/utils)), and write down your RSK account information.
 2. Then use our [Testnet Explorer](https://explorer.testnet.rsk.co) or [Mainnet Explorer](https://explorer.rsk.co) to see your SBTC balance (remember that RSK addresses must start with `0x`). 
## From SBTC to BTC
:exclamation: **Before start:** read [release requirements](BTC-SBTC-conversion#releasing-from-sbtc-to-btc).

 1. Add your obtained RSK private key to your RSK node. Replace `RSKConvertedPrivateKey`, `RSKNode` and `RSKNodePort` and run this command:
```
  $ curl -X POST --data '{"method":"personal_importRawKey", "params":["<RSKConvertedPrivateKey>", "<passPhraseToEncryptPrivKey>"], "jsonrpc":"2.0", "id":1}' http://<RSKNode>:<RSKNodePort>
```
 2. Unlock your account for transfers. Replace `RSKAddress`, `passPhraseJustUsedToEncryptPrivKey`, `RSKNode` and `RSKNodePort` and run:
```
  $ curl -X POST --data '{"method":"personal_unlockAccount", "params":["<RSKAddress>", "<passPhraseJustUsedToEncryptPrivKey>", ""], "jsonrpc":"2.0", "id":1}' http://<RSKNode>:<RSKNodePort>
```
 3. Transfer your desired amount. Replace `RSKAddress`, `valueToReleaseInWeis`, `RSKNode` and `RSKNodePort` and run:
```
  $ curl -X POST --data '{"method":"eth_sendTransaction", "params":[{"from": "<RSKAddress>", "to": "0x0000000000000000000000000000000001000006", "gasPrice": 59240000, "gas": 44000, "value": <valueToReleaseInWeis>}], "jsonrpc":"2.0", "id":1}' http://<RSKNode>:<RSKNodePort>
```
4. Wait the stipulated time and check your BTC balance.
