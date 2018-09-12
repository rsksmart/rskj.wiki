### Summary
This document describes the **2-way peg** mechanism. 
This is for converting BTC to SBTC to use within the RSK Blockchain (we called it '**lock**') or for transferring your SBTC balance back to the BTC network (we called it '**release**').

Read about:
- [Lock requirements](#locking-from-btc-to-sbtc)
- [Release requirements](#releasing-from-sbtc-to-btc)
- [Step by step instructions](#step-by-step-instructions)


## Locking: from BTC to SBTC
The lock process consists on sending an amount from your BTC account to RSK Federation. It would take a time and then you will see the amount you send in an RSK account.

### Requirements 
You must consider the following requirements:
- #### From address
    - You need a P2PKH (pay to public key hash) Bitcoin address.
    - The address must be **whitelisted** ([what's to be whitelisted?](Whitelisting-in-RSK)).
- #### Amount
    - The minimum amount to lock is **0.01 BTC** for Testnet and Mainnet.
- #### To address
    - Get it by using  [MyCrypto](https://mycrypto.com/contracts/interact) (select the RSK network, the Bridge contract is one of the existing contracts) or invoking `getFederationAddress` method of the Bridge contract at address: `0x0000000000000000000000000000000001000006` (for testnet or mainnet.
- #### Confirmation time
    - You have to wait a minimum of 100 confirmations + a minimum of 5 minutes for checking your SBTC balance

## Releasing: from SBTC to BTC
The release process consists on sending an amount from your RSK account to the Bridge contract. It would take a time and then you will see the amount you send in your BTC account.

### Requirements 
You must consider the following requirements:
- #### From address
    - It's the RSK address where you've the funds.
- #### Amount
    - The minimum amount to release is **0.005 SBTC** for Testnet and **0.008 SBTC** for Mainnet.
- #### To address
    - It's the Bridge contract address: `0x0000000000000000000000000000000001000006` (for testnet or mainnet.
- #### Confirmation time
    - Wait 4000 RSK confirmations/blocks and + at least 10 more minutes for your funds to arrive to your BTC address.


## Step by step instructions
You can try the peg process using your hardware wallet (if you have) or not:
- [Having a Trezor](Peg-using-trezor)
- [Having a Ledger](Peg-using-ledger)
- [Not having any HW](Peg-using-node-and-console)


