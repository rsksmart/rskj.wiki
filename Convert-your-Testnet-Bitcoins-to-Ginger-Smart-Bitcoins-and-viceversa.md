## Summary

This document allows you to convert Testnet Bitcoins to RSK's Ginger Tesnet Smart Bitcoins and viceversa.
The process is popularly known as the 2-Way peg.


## Requirements

- You will need [bitcoin-qt](https://bitcoin.org/en/download) or [bitcoind](https://bitcoin.org/en/full-node) installed.
- You will need RPC access to an RSK node
- You will need [web3](https://github.com/ethereum/wiki/wiki/JavaScript-API) to interact with the node.


## Sending money from BTC to RSK

1. Start `bitcoin-qt` or `bitcoind` on Bitcoin Testnet, e.g.:
    - Bitcoin-Qt:
        ```bash
        $ <path_to_bitcoin-qt>/bitcoin-qt --testnet -server -rpcuser=<yourUser> -rpcpassword=<yourPassword>
        ```
    - Bitcoind:
        ```bash
        $ <path_to_bitcoind>/bitcoind --testnet -server -rpcuser=<yourUser> -rpcpassword=<yourPassword>
        ```


2. Wait for the Bitcoin blockchain to be up-to-date.


3. Make sure you have some Testnet BTCs to spend.


4. Send a tx from bitcoind/bitcoin-qt to the federation address.
    - Federation address is: `2NBPystfboREksK6hMCZesfH444zB3BkUUm`
    - Minimum value is: 0.01 BTC
    - If using bitcoin-qt press "Send" button and follow the instructions on screen
    - If using bitcoind, execute the following command: 
        ```bash
        $ curl --user <yourUser>:<yourPassword>  --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "<sendtoaddress>", "params": ["2NBPystfboREksK6hMCZesfH444zB3BkUUm", <valueToSend> ] }' -H 'content-type: text/plain;' http://<bitcoinIpAddress>:18332
        ```


5. Get the bitcoin tx hash.
    - If using bitcoin-qt:

        a. Go to the "Transactions" pane, right click on the tx and click the menu option “Copy transaction id”.

        b. You will get something similar to this: `01a3fb66c7b227e762b5ff429ed5936da0dd4efe9a70ea82337816974213e1da`. Paste this id in a text document or similar, you will need this in the next step.

        c. In case the id ends with `-000`, remove this trail and keep the rest of the id.

*If using bitcoind you will get the tx hash when you execute the -"sendtoaddress"- method in the previous step.*


6. Get the BTC address that sent the BTC.

    a. Open a web browser and go to: [https://www.blocktrail.com/tBTC](https://www.blocktrail.com/tBTC) or to any other Bitcoin Testnet block explorer. 

    b. Search for the tx id obtained in the previous step.

    c. The address that sent the BTC corresponds to the first input address in the tx. For instance, in [this transaction](https://www.blocktrail.com/tBTC/tx/01a3fb66c7b227e762b5ff429ed5936da0dd4efe9a70ea82337816974213e1da) the first input address is `mtZ81BSxSUr2BBhLhXGVwMQSVapgUEEuTn`. The first input should spend a P2PKH (pay to public key hash) output, i.e. the most common output in bitcoin (Addresses in Testnet start with "m" or "n").

    d. Copy the address.


7. Get the private key of the address that sent the BTC. Execute the following command in a terminal:
     ```bash
    $ curl --user <yourUser>:<yourPassword>  --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "dumpprivkey", "params": ["<btcAddressThatSentTheBtc>"] }' -H 'content-type: text/plain;' http://<bitcoinIpAddress>:18332
    ```
*You will get something like to this: `cNbFnUdfYFMzZRd2QtcmnErMuEJuraxk784fTbSPyd5xWzt1AxyV`.*


8. Convert the private key to RSK format. Use the following util: [https://utils.rsk.co](https://utils.rsk.co) 


9. Add the private key to your RSK node (optional). Use the private key you got in the previous step. Execute the following two methods:
     ```bash
    $ curl -X POST --data '{"jsonrpc":"2.0","method":"personal_importRawKey","params":["<RSKConvertedPrivateKey>", "<passPhraseToEncryptPrivKey>"],"id":71}' http://<RSKNode>:<RSKNodePort>

    $ curl -X POST --data '{"jsonrpc":"2.0","method":"personal_unlockAccount","params":["<RSKAddressAsReturnedByImportRawKey>", "<passPhraseJustUsedToEncryptPrivKey>", ""],"id":71}' http://<RSKNode>:<RSKNodePort>
    ```

*(RPC personal module should be enabled on the RSK node)*


10. Get your RSK account address. Your RSK account address was shown to you when you used [https://utils.rsk.co](https://utils.rsk.co) and when you added the private key to the RSK node.


11. Please note that if your node is configured with the database reset setting in true (check your RSK node configuration file), you will have add your private key to your node every time your node is restarted.


12. Check that funds have arrived in RSK- You have to wait for 10 BTC Testnet confirmations, and afterwards around 5 minutes until funds arrive in your RSK account. Execute the following command in the RSK command console: 
    ```nodejs
    > web3.eth.getBalance("<RSKAccountAddress>");
    ```
*(RSK account address must start with "0x").*


## Sending money from RSK to BTC

1. Check if your bitcoind/bitcoin-qt already has your private key. If you have transferred funds from BTC to RSK, and you are now using the same RSK account address that received the funds to transfer back to BTC, then the BTC funds will be received at the original BTC address that sent the funds to RSK. If this is your case, and you have not deleted your bitcoind/bitcoin-qt database, you don’t need to obtain your private key nor add it to bitcoind/bitcoin-qt since it is already there, and you can skip steps until step #5. 


2. Obtain the private key of the RSK sender account:
    - A sample private key is `1e1f57ca1bc380a6c79eb14668fe5756328583df91f524ee6a7a35ee11bd04f6`
    - Obtaining the key from the configuration file. If you put your private key in the RSK node configuration file, you can get it from there. See the `wallet` section of the configuration file, here is an example:
        ```
        wallet {
            accounts = [
                {
                    privateKey = "d19d0cc994e7be8497430f99018143dccf8533ac28a590c47f1a15800693387b"
                    publicKey = "041dc00e2027add16e8526e8b3f26af463a770899fdd11dc29f7862e39bfa4316608c76bc89521d75947233287698426fb7dd9acd34f794735235e00f75e28962d"
                    address = "db26f581cae26d743691cf327bdf517914fdba1f"
                }
            ]
        }
        ```
    - Obtaining a private key added with personal_importRawKey or with `web3.personal.newAccount()`
        ```bash
        $ curl -X POST --data '{"jsonrpc":"2.0","method":"personal_dumpRawKey","params":["<RSKAccountAddressStartingWith0x>"],"id":71}' http://<RSKNode>:<RSKNodePort>
        ```

    - If you get an "Address private key is locked or could not be found in this node" message, unlock the account and then run the `personal_dumpRawKey` command again.
        ```
        $ curl -X POST --data '{"jsonrpc":"2.0","method":"personal_unlockAccount","params":["<RSKAccountAddressStartingWith0x>", "<passPhraseUsedToEncryptPrivKey>", ""],"id":71}' http://<RSKNode>:<RSKNodePort>
        ```


3. Convert the private key to BTC format using [https://utils.rsk.co](https://utils.rsk.co)


4. Import private key to bitcoind/bitcoin-qt using rpc
    ```bash
    $ curl --user <yourUser>:<yourPassword>  --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "importprivkey", "params": ["<privateKeyInBtcFormat>"] }' -H 'content-type: text/plain;' http://<bitcoinIpAddress>:18332
    ```


5. Send the funds you want to transfer from RSK to the Bridge contract. Connect to the RSK command console of your node and run:
    - Source RSK account address must start with "0x". 
    - Bridge contract address is `0x0000000000000000000000000000000001000006`. 
    - Minimum value is: 5000000000000000 wei SBTC (0.005 SBTC)
    - The gas price `1000` is just a recommended gas price to start with, if your transaction is not mined, try a higher gas price. 
    - The returned value is the RSK tx hash.

    ```nodejs
    > web3.eth.sendTransaction({from: '<sourceRSKAccountAddress>', to: '<bridgeContractAddress>', gasPrice: 1000, gas: 100000, value:<amountToSendExpressedInWei>});
    ```

6. Check you received the funds on bitcoind/bitcoin-qt. Wait 10 RSK confirmations and then wait for around 10 minutes until funds arrive in RSK. It may take longer if a lot of transfers from RSK to BTC are being done at the same time.