[MyCrypto](https://mycrypto.com/) is a multi-network wallet that provides many features to manage your accounts. This article explains different features available for RSK.

Some features are only available in the desktop app. Download it [here](https://download.mycrypto.com).

# Using MyCrypto
In first place, we must select RSK network. Choose RSK in the network selector at top menu, in the _Other Networks_ section. Consider MainNet and TestNet availability.

> RSK checksum address encoding is automatically integrated with MyCrypto. It's advisable to use checksummed addresses.

## Create new RSK account
Go [here](Get-an-RSK-account-using-MyCrypto) to read about how to get an RSK wallet using MyCrypto.

## Interact with tokens

1. Go to **Send & Receive > Send Ether & Tokens**
2. Unlock your account using your favourite method.
2. Check your token is listed in token balances. You can _Scan for tokens_ or _Add custom token_ manually.
3. Send tokens using the same input used to send transaction. Beside amount field select token to send.
4. Send your tokens!

## Interact with Smart Contracts
1. Go to **Tools > Interact with Contracts**.
2. Enter contract address and provide an ABI, or select one of the _existing contracts_.
3. Interact!

### Interact with RSK bridge contract

You can get the federation address using the existing contract called **Bridge**. 
1. Go to **Tools > Interact with Contracts**.
2. Select the preloaded Bridge contract. 
3. Access to it and read `getFederationAddress` method.
4. It returns the Federation Address.

## Other available features
- **[Broadcast transaction](https://mycrypto.com/pushTx)** Send to the network a transaction you've signed offline.
- **[TX Status](https://mycrypto.com/tx-status)**: track your transaction once it's sent.
- **[View Wallet Info](https://mycrypto.com/account/info)**: view your account information. 
