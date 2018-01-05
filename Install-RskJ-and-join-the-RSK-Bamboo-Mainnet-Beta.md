There are some ways to install and run the RSK node:

 * [Using RskJ Ubuntu Package](#using-rskj-ubuntu-package)
 
 * [Using RskJ Fat (or Uber) JAR](#using-rskj-fat-or-uber-jar) (or compiling it yourself).
 
 * [Using RSK Docker Container](#using-docker-container)
 
 * [Using AWS Marketplace AMI](#launching-the-aws-marketplace-ami)

 * [Using Azure](#using-azure)

See the [recommended minimum requirements](https://github.com/rsksmart/rskj/wiki/Node-Minimum-Requirements).

## Using RskJ ubuntu package

### PPA
You can install RskJ on Ubuntu using our PPAs for Ubuntu:
```bash
$ sudo add-apt-repository ppa:rsksmart/rskj
$ sudo apt-get update
$ sudo apt-get install rskj
```

The installed repo public key Fingerprint is 5EED 9995 C84A 49BC 02D4  F507 DF10 691F 518C 7BEA  Also, the public key could be found in [Ubuntu Key Server](http://keyserver.ubuntu.com:11371/pks/lookup?op=get&search=0xDF10691F518C7BEA).

### Direct download
The RskJ Ubuntu Package for [Bamboo 0.4.0](https://github.com/rsksmart/rskj/releases) can also be [downloaded](https://launchpad.net/~rsksmart/+archive/ubuntu/rskj/+packages). If so, you should first install openjdk-8-jre for Ubuntu Xenial and oracle-java8-installer for Ubuntu Trusty.

Once Java is installed, move to the directory where you have the .deb file and run:
```bash
$ dpkg -i rskj_0.4.0~yourUbuntuVersionName_amd64.deb
```

The packages SHA256 are:
```bash
e8ca493cf2dffd8a2655f2f4b4b7eaa8ccf1e748977af1b554a80b8e10462784  rskj_0.4.0_trusty_amd64.deb
da68147d9d754f2836879af38917ddc2e76a47d4d655867c043b331887edfc2d  rskj_0.4.0_trusty_i386.deb
c807aa9b1715d7182b1c6079254409498afcd767a255cb206bbacf129b120f27  rskj_0.4.0_xenial_amd64.deb
d847ebe501382f7e8ff17369b031a308a3126a689d424e15c00515d1a76ed3b5  rskj_0.4.0_xenial_i386.deb
49f49d4b3a79ab3ee80de271b07fcccb79e71a56d1f65943ccb81ef6f2a73fa2  rskj_0.4.0_zesty_amd64.deb
df5e863df3185d2e00f181dca4af44d34e7825b0cb2275499c6462e1d41610d3  rskj_0.4.0_zesty_i386.deb
```


The installer will configure your node in the following paths:

 * `/etc/rsk`: The directory where the config files will be placed.
 
 * `/usr/share/rsk`: The directory where the RskJ JAR will be placed.
 
 * `/var/lib/rsk/database`: The directory where the database will be stored.
 
 * `/var/log/rsk`: The directory where the logs will be stored.

 To start the node:
 ```bash
 $ sudo service rsk start
```

 To stop the node:
```bash
 $ sudo service rsk stop
```

 To restart the node:
```bash
 $ sudo service rsk restart
```
Note: This installer does not include the Solidity Compiler. If you want to install it, please refer to [Solidity Docs](http://solidity.readthedocs.io/en/develop/installing-solidity.html).

## Using RskJ Fat (or Uber) JAR

The Fat JAR or Uber JAR can be [downloaded](https://github.com/rsksmart/rskj/releases) or compiled. Compilation can be done in a [reproducible way](https://github.com/rsksmart/rskj/wiki/Reproducible-Build) or [not](https://github.com/rsksmart/rskj/wiki/Compile-and-run-a-RSK-node-locally).

Once you have the JAR, you should install the [Solidity Compiler](https://github.com/rsksmart/rskj/wiki/Install-Solidity-compiler) and the Java 8 JDK.
Also you should download the node sample config file [for mainnet](https://github.com/rsksmart/rskj/blob/master/rskj-core/src/main/resources/config/rsk-sample.conf) or [for testnet](https://github.com/rsksmart/artifacts/blob/master/rskj-ubuntu-installer/config/testnet.conf).

Next step is to complete your configuration by generating your node keys and identifiers.
The following command creates an unique identifier for the node and generates a valid key to be used:

```bash
$ java -cp <PATH-TO-THE-RSKJ-FATJAR> co.rsk.GenNodeKeyId
{
   "privateKey": "47e50ddc101094b1a078c52507fb65d5a30cf492a69d1520e2b2a7de40c6a3ad",
   "publicKey": "0477a96a97e274113fd4519b01fa968b5706f3d2b5e70fa7a4b6c2fa09a1c6cddeca837419ba4874767cb533601f3f601976f871bc1287c35aef24e10d47254481",
   "address": "6512be26a5f9bb9fc1badbf8274d9121b7a8c296",
   "nodeId": "77a96a97e274113fd4519b01fa968b5706f3d2b5e70fa7a4b6c2fa09a1c6cddeca837419ba4874767cb533601f3f601976f871bc1287c35aef24e10d47254481"
}
```
You can use the generated values to replace in the config file:

* `<NODE_ID>` with the generated `nodeId`

* `<PRIVATE_KEY>` with the generated `privateKey`

Other values that should be configured are:
* `<DATABASE_PATH>` should be replaced with the path to the directory where the database will be stored.

* `<SOLC_PATH>` should be replaced with the path to the solidity compiler binary. If you don't have one compiler installed, you can point it to a dummy executable file (ex /bin/false)

When everything is configured, you can run the node by executing
```bash
$ java -Drsk.conf.file=<PATH-TO-THE-CONFIG-FILE> -cp <PATH-TO-THE-RSKJ-FATJAR> co.rsk.Start 
```

- Replace `<PATH-TO-THE-CONFIG-FILE>` with your path to the config file. As an example: `C:/RskjCode/rsk-sample.conf`
- Replace `<PATH-TO-THE-RSKJ-FATJAR>` with your path to the jar file. As an example: `C:/RskjCode/rskj-core-0.4.0-BAMBOO-all.jar`


## Using Docker Container 
This only can be done in a machine that is already [running Docker](https://docs.docker.com/engine/installation/).

First of all, download the RSK `Dockerfile` and `supervisord.conf` from [artifacts repo](https://github.com/rsksmart/artifacts/tree/master/Dockerfiles/RSK-Node).
Then build the container by running:
```bash
docker build -t rsk-node .
```

When the build finish, you have a container ready to run RSK. To run the container, execute:
```bash
docker run -d --name rsk-node-01  -p 4444:4444 -p 50505:50505 rsk-node
```

## Launching the [AWS Marketplace AMI](https://aws.amazon.com/marketplace/pp/B074KSBHCG?qid=1503605606214&sr=0-1&ref_=srh_res_product_title)
1. On the Launch with EC2 page, choose the RSK Bamboo TestNet Node.

2. Select the Region from the drop-down list.

  The hourly usage charges for your region are shown under Pricing Details.

3. Click the **Launch with EC2 Console** button for your region.

  The window to select the instance type displays.

  Select the General purpose tab for the supported instance types. Select the instance type.

  Click the **Next: Configure Instance Details** button.

4. Configure the instance details.

  * Using the Network drop-down list, select the network option.

    * Select a VPC subnet from the drop-down menu. 

      Keep in mind that this determines the availability zone of your instance.

  * Select the availability zone from the drop-down menu.

  * Select additional options available from AWS.

5. Click the **Next: Add Storage** button.

6. Keep the default hard drive settings.

  (Optional) Add another EBS for additional storage.

7. (Optional) Enter the tag information as needed.

  Click the **Next: Configure Security Groups** button.

8. (Optional) Choose one of the following:

  * Create a new Security Group.

  * Select an existing Security Group.

  Click the **Review and Launch** button.

9. Review the RSK Bamboo TestNet Node configuration. Don't forget our [recommended minimum requirements](https://github.com/rsksmart/rskj/wiki/Node-Minimum-Requirements).

  Click **Launch**.

10. When prompted, enter the key pair information. The key pair consists of a public key stored in AWS and your private key used to authenticate access to the instance. Do one of the following:

  a. Choose an existing key pair, or

  b. Create a new key

11. Click **Launch Instance**

  It takes approximately ten minutes to deploy the AMI instance. You can view the status by clicking on
the Instances link on the menu.

  Wait for the State to show Running and the Status Checks to show passed.

## Using Azure

On Azure, create a resource. Search for *RSK Bamboo Testnet Node* and click *Create*.
![RSK-Azure](img/howToInstallAndRun/Azure-RSK-Node.png)

You will see 4 steps:

1) Basics: complete this step with your information. Choose a name for the node, user name, password, subscription and resource group.

![Step1](img/howToInstallAndRun/Azure-Step1.png)

2) Size: select your VM options. Don't forget our [recommended minimum requirements](https://github.com/rsksmart/rskj/wiki/Node-Minimum-Requirements).

![Step2](img/howToInstallAndRun/Azure-Step2.png)

3) Settings: configure optional features.

4) Summary: review the summary of what you have set and press *Create*.

Wait for Azure to finish the deployment of the node and that's all!


# Utilities

## Bamboo Testnet

* You can find the stats of the network in [Testnet RSK Stats](https://stats.testnet.rsk.co)

* A blockchain explorer can be found in [Testnet Explorer](https://explorer.testnet.rsk.co)

* Smart BTC to use in the testnet can be easily asked in the faucet [Testnet Faucet](https://faucet.testnet.rsk.co)

## Bamboo Mainnet

* You can find the stats of the network in [Mainnet RSK Stats](https://stats.rsk.co)

* A blockchain explorer can be found in [Mainnet Explorer](https://explorer.rsk.co)

