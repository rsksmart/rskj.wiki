# Connecting a an RSK node to the Testnet

There are 2 ways to install and run the rsk node:

 * [Using rskj ubuntu package](#using-rskj-ubuntu-package)
 * [Using rskj fatjar](#using-rskj-fatjar) (or compiling it yourself).


## Using rskj ubuntu package
You can download the rskj ubuntu package for Ginger 0.2.0 from [here](https://github.com/rsksmart/rskj/releases). 

Once the installer has been downloaded, you should install the dependencies. The dependencies are:

For ubuntu xenial:
 * openjdk-8-jdk
 * solc (>= 0.4.9)

For ubuntu trusty:
 * oracle-java8-installer
 * solc (>=0.4.9)

Once the dependencies are installed, move to the directory where you have the .deb file and run:
```base
$ dpkg -i rskj_0.2.0.yourUbuntuVersionName_amd64.deb
```

The installer will configure your node in the following paths:
 * `/etc/rsk`: The directory where the config files will be placed.
 * `/usr/share/rsk`: The directory where the rskj jar will be placed.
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


## Using rskj fatjar

The fatjar can be downloaded from [here](https://github.com/rsksmart/rskj/releases) or [[compiled in a reproducible way|Reproducible-Build]].

Once you have the jar, you should install solc and the java 8 jdk and download the [node sample config file](https://github.com/rsksmart/rskj/blob/master/rskj-core/src/main/resources/config/rsk-sample.conf).

Once solc and java 8 jdk are installed, you should complete your configuration by generating your node keys and indentifiers.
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
* `<SOLC_PATH>` should be replaced with the path to the directory where the solidity compiler binary is installed.
* `<COINBASE_SECRET>` should be replaced with any random string.

When everything is configured, you can run the node by executing
```bash
$ java -Drsk.conf.file=<PATH-TO-THE-CONFIG-FILE> -cp <PATH-TO-THE-RSKJ-FATJAR> co.rsk.Start 
```

# Utilities for the Ginger Testnet
* You can find the stats of the network in [https://stats.rsk.co](https://stats.rsk.co)
* A blockchain explorer can be found in [https://explorer.rsk.co](https://explorer.rsk.co)
* Smart BTC to use in the testnet can be easily asked in the faucet [https://faucet.rsk.co](https://faucet.rsk.co)