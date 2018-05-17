Following the instructions below you will install and run a RSK node in Azure connected to **RSK MainNet** (by default). Then you can:
- [Switch network](#switch-network)
- [Enable RPC calls](#enable-rpc-calls)

## Install the node using Azure
1. On Azure, create a resource. 

![create-resource](img/azure/create-resource.png)

2. Search for **RSK**, choose the node's version and click *Create*.

![RSK-Azure](img/azure/search-rsk.png)

3. You will see 4 steps after deploying the node:

    1. Basics: complete this step with your information. Choose a name for the node, user name, password, subscription and resource group.

    ![Step1](img/azure/Azure-Step1.png)

    2. Size: select your VM options. Check [recommended minimum requirements](https://github.com/rsksmart/rskj/wiki/Node-Minimum-Requirements).

    3. Settings: configure optional features.

    4. Summary: review the summary of what you have set and press *Create*.

Wait for Azure to finish the deployment.

4. Initialize RSK node configuration file settings (you can do it while [switching network](#switch-network)).
    1. Get a `privateKey` with the _GenNodeKeyId_ following [this](https://github.com/rsksmart/rskj/wiki/How-to-initialize-RSK-node-configuration-file-settings) guide.
    2. [Connect your computer to the node using bash](#connect-your-computer-to-the-node-using-bash).
    3. Edit configuration file using `vi`:

    ```bash
    sudo service rsk stop
    cd /etc/rsk
    sudo vi <NETWORK>.conf
    ```
    Replace `<NETWORK>` with the network you are using. If you have not switched it, by default it is MainNet.
    Navigate to `peer.privateKey` in the config file and press `i` to enable insert mode.
    Paste the `privateKey` you got running _GenNodeKeyId_. 
    Then press `ESC` to exit insertion and `:wq` to write changes and quit `vi`.

    4. Restart RSK service:
    ```bash
    sudo service rsk start
    ```

That's all! You have your own node running on an Azure Service.

## Switch network
If you want to switch your node to MainNet, TestNet, or RegTest mode:
1. [Connect your computer to the node using bash](#connect-your-computer-to-the-node-using-bash)

2. Run
- For RegTest:
```bash
sudo service rsk stop
cd /etc/rsk
sudo rm -f node.conf
sudo ln -s regtest.conf node.conf
sudo service rsk start
```

- For TestNet:
```bash
sudo service rsk stop
cd /etc/rsk
sudo rm -f node.conf
sudo ln -s testnet.conf node.conf
sudo service rsk start
```

- For MainNet
```bash
sudo service rsk stop
cd /etc/rsk
sudo rm -f node.conf
sudo ln -s mainnet.conf node.conf
sudo service rsk start
```
Running these instructions in bash, you are:
- Stopping RSK service in Azure, 
- Moving to RSK configuration folder (`cd`). 
- Removing `node.conf`, that is a symbolic link to the configuration you're using (`rm` deletes it).
- Linking `node.conf` with the configuration file you decide (`ls` with the `-s` option, it makes symbolic (or _soft_) links). The node is configured to read directly from the `node.conf` link.
- Restarting the service.

## Enable RPC calls
1. Enable 4444 port. That is the default RSK port for RPC calls.

Navigate to the virtual machine where you are runing RSK. Go to networking configuration.

![networking](img/azure/networking.png)

Add an _inbound port rule_ with the following options:

![security-rule](img/azure/security-rule.png)

>:exclamation: Important: this is a basic configuration that enables any call. Any other options can be added. At least you must maintain the destination to 4444.

You should get something like this:

![port-4444](img/azure/port-4444.png)

2. [Connect your computer to the node using bash](#connect-your-computer-to-the-node-using-bash)

2. Edit configuration file

```bash
sudo service rsk stop
cd /etc/rsk
sudo vi <NETWORK>.conf
```
Replace `<NETWORK>` with the network you are using. If you have not switched, by default it's MainNet.

Press `i` to enable insert mode. Edit the following values:
- `rpc.address = "0.0.0.0"`
- `rpc.host = ["AZURE_SERVICE_VM_IP"]`. You can also add `localhost` and/or your node's `DNS`.

Then press `ESC` to exit insertion and `:wq` to write changes and quit `vi`.
Restart RSK service.
```bash
sudo service rsk start
```
> If needed, change `cors` value.

4. Test your connection
```bash
curl -s -X POST -H "Content-Type:application/json" -d '{"jsonrpc":"2.0","method":"eth_blockNumber", "params":[],"id":666}' http://<YOUR_IP>:4444
```
Should return something like:
```
{"jsonrpc":"2.0","id":666,"result":"0x70d03"}
```

### Connect your computer to the node using bash
In a terminal run:
```bash
ssh user@server
```

To get user and server navigate to RSK virtual machine and go to the _Overview_ window. Open _Connect_ option in the top left corner.
![connect](img/azure/connect.png)

Copy and paste the text in _Ḷogin using VM local account_ in the console
![logssh](img/azure/logssh.png)

## Any problems?
We hope our [Troubleshooting section](Troubleshooting) can help you!

