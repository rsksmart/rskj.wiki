Following the instructions below you will install and run the RSK node and it will work connected to **RSK MainNet** (by default). 

Then you can [switch to TestNet or RegTest](#switch-from-mainnet-to-testnet-or-regtest-mode).

## Install the node using Azure
These are the steps to run the node:
On Azure, create a resource. Search for *RSK*, choose the node's type/version and click *Create*.

![RSK-Azure](img/howToInstallAndRun/Azure-RSK-Node.png)

You will see 4 steps:

1) Basics: complete this step with your information. Choose a name for the node, user name, password, subscription and resource group.

![Step1](img/howToInstallAndRun/Azure-Step1.png)

2) Size: select your VM options. Don't forget our [recommended minimum requirements](https://github.com/rsksmart/rskj/wiki/Node-Minimum-Requirements).

![Step2](img/howToInstallAndRun/Azure-Step2.png)

3) Settings: configure optional features.

4) Summary: review the summary of what you have set and press *Create*.

Wait for Azure to finish the deployment of the node and that's all!

## Switch from MainNet to TestNet or RegTest Mode
If you want to switch your node from MainNet to TestNet/RegTest mode, you should connect a bash to the node and run:

- For TestNet:
```
sudo service rsk stop
cd /etc/rsk
sudo rm -f node.conf
sudo ln -s testnet.conf node.conf
sudo service rsk start
```

- For RegTest:
```
sudo service rsk stop
cd /etc/rsk
sudo rm -f node.conf
sudo ln -s regtest.conf node.conf
sudo service rsk start
```

Also, if you want to return to MainNet mode:
- For MainNet
```
sudo service rsk stop
cd /etc/rsk
sudo rm -f node.conf
sudo ln -s mainnet.conf node.conf
sudo service rsk start
```

# Any problems?
We hope our [Troubleshooting section](Troubleshooting) can help you!
