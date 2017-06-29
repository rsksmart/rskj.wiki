# Connecting a RSK node to the Testnet

There are 3 ways to install and run the rsk node:

 * [Using RskJ ubuntu package](#using-rskj-ubuntu-package)
 * [Using RskJ fatjar](#using-rskj-fatjar) (or compiling it yourself).
 * [Using rsk docker container](#using-docker-container)


## Using RskJ ubuntu package

### PPA
You can install rskj on ubuntu using our PPAs for Ubuntu
```bash
$ sudo add-apt-repository ppa:rsksmart/rskj
$ sudo apt-get update
$ sudo apt-get install rskj
```

The installed repo public key Fingerprint is 5EED 9995 C84A 49BC 02D4  F507 DF10 691F 518C 7BEA  Also, the public key could be found in [Ubuntu Key Server](http://keyserver.ubuntu.com:11371/pks/lookup?op=get&search=0xDF10691F518C7BEA)

### Direct download
The RskJ ubuntu package for [Ginger 0.2.2](https://github.com/rsksmart/rskj/releases) can also be [downloaded](https://launchpad.net/~rsksmart/+archive/ubuntu/rskj/+packages). If so, you should first install openjdk-8-jre for Ubuntu Xenial and oracle-java8-installer for Ubuntu Trusty.

Once java is installed, move to the directory where you have the .deb file and run:
```bash
$ dpkg -i rskj_0.2.2~yourUbuntuVersionName_amd64.deb
```

The package SHA256 are:
```bash
b6d63f17592efa9e8e20e1261a37f87df68a2a908ed71d6aaf7cb6c285de2b36  rskj_0.2.2-trusty_amd64.deb
43e8e54b58a54219f0feb92e93d8e14c6fbc39865c7df52741543bfe12e3e494  rskj_0.2.2-trusty_i386.deb
86050f29e5bc11cfb046374761857d39a6c792cbbf97ba92e5e2aef6d65b32be  rskj_0.2.2-xenial_amd64.deb
2330f7430b8d5976e4dcd344e28f40a691a82b7f6f9de358d92f0c1f77fd1df0  rskj_0.2.2-xenial_i386.deb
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
Note: This installer does not include the solidity compiler. If you want to install, please refer to [Solidity Docs](http://solidity.readthedocs.io/en/develop/installing-solidity.html).

## Using RskJ fatjar

The fatjar can be [downloaded](https://github.com/rsksmart/rskj/releases) or compiled. Compilation can be done in a [reproducible way](https://github.com/rsksmart/rskj/wiki/Reproducible-Build) or [not](https://github.com/rsksmart/rskj/wiki/Compile-the-node).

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
* `<SOLC_PATH>` should be replaced with the path to the solidity compiler binary. If you don't have one compiler installed, you can point it to a dummy executable file (ex /bin/false)
* `<COINBASE_SECRET>` should be replaced with any random string.

When everything is configured, you can run the node by executing
```bash
$ java -Drsk.conf.file=<PATH-TO-THE-CONFIG-FILE> -cp <PATH-TO-THE-RSKJ-FATJAR> co.rsk.Start 
```

## Using docker container.
This only can be done in a machine that is already [running Docker](https://docs.docker.com/engine/installation/).

At first, download the rsk `Dockerfile` and `supervisord.conf` from [artifacts repo](https://github.com/rsksmart/artifacts/tree/master/Dockerfiles/RSK-Node).
Once you have downloaded the necesary files, build the container by running:
```bash
docker build -t rsk-node .
```

Whe the build finish, you have a container ready to run rsk. To run the container, excecute:
```bash
docker run -d --name rsk-node-01  -p 4444:4444 -p 50505:50505 rsk-node
```

# Utilities for the Ginger Testnet
* You can find the stats of the network in [https://stats.rsk.co](https://stats.rsk.co)
* A blockchain explorer can be found in [https://explorer.rsk.co](https://explorer.rsk.co)
* Smart BTC to use in the testnet can be easily asked in the faucet [https://faucet.rsk.co](https://faucet.rsk.co)