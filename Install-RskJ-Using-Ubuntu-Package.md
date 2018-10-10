Following the instructions below you will install and run the RSK node.
By default, the node connects to MainNet. If you want to change the network read [this section](Switching-networks).
If you want to change some configuration, please refer to our [RSK node configuration section](RSK-node-configuration).

## PPA
You can install RskJ on Ubuntu using our PPAs for Ubuntu:
```bash
$ sudo add-apt-repository ppa:rsksmart/rskj
$ sudo apt-get update
$ sudo apt-get install rskj
```

The installed repo public key Fingerprint is 5EED 9995 C84A 49BC 02D4  F507 DF10 691F 518C 7BEA.

Also, the public key could be found in [Ubuntu Key Server](http://keyserver.ubuntu.com:11371/pks/lookup?op=get&search=0xDF10691F518C7BEA).

## Direct download
The RskJ Ubuntu Package for [Orchid 0.5.2](https://github.com/rsksmart/rskj/releases) can also be [downloaded](https://launchpad.net/~rsksmart/+archive/ubuntu/rskj/+packages). 

If so, you should first install `openjdk-8-jre` or `oracle-java8-installer`.

Once Java is installed, move to the directory where you have the .deb file and run:
```bash
$ dpkg -i rskj_0.5.2~yourUbuntuVersionName_amd64.deb
```

The packages SHA256 are:
```bash
771c0a31a7a87474558271fb24cc4a45dcd7dfdfe93c53ee7be6209a358a1ea6  rskj_0.5.2_bionic_amd64.deb
c141ba55bdc8e5f14ab2af7a8398d904f9562154962f82a4debb229d61d57ce3  rskj_0.5.2_bionic_i386.deb
32beb982a1adf40e437860491aed816e5565c6005d5ca23dace2763beec80161  rskj_0.5.2_trusty_amd64.deb
7bed82539a95ebb96ae6bcfb8325bb273d8d20917f010acc125610d5201f4afb  rskj_0.5.2_trusty_i386.deb
ea6121de4c8338c3272e4778bf1be521cce5327668f37d66de8d29548fbff5d2  rskj_0.5.2_xenial_amd64.deb
6170bdf38fbd138b4ec784840b20db4ed095dea9504845c860f12c27ae494587  rskj_0.5.2_xenial_i386.deb
```


The installer will configure your node in the following paths:

 * `/etc/rsk`: the directory where the config files will be placed.
 
 * `/usr/share/rsk`: the directory where the RskJ JAR will be placed.
 
 * `/var/lib/rsk/database`: the directory where the database will be stored.
 
 * `/var/log/rsk`: the directory where the logs will be stored.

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

# Any problems?
We hope our [Troubleshooting section](Troubleshooting) can help you!
