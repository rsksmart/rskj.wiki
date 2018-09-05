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
The RskJ Ubuntu Package for [Orchid 0.5.0](https://github.com/rsksmart/rskj/releases) can also be [downloaded](https://launchpad.net/~rsksmart/+archive/ubuntu/rskj/+packages). 

If so, you should first install `openjdk-8-jre` or `oracle-java8-installer`.

Once Java is installed, move to the directory where you have the .deb file and run:
```bash
$ dpkg -i rskj_0.5.0~yourUbuntuVersionName_amd64.deb
```

The packages SHA256 are:
```bash
611e59bab86239518d7422800a6730b3d2cc64b4ce00d72e62728e8a2450794e  rskj_0.5.0_trusty_amd64.deb
147ed8dacc05ed932011bbfa40324e58babf2a0e59dffe07ba4f559e59d535c8  rskj_0.5.0_trusty_i386.deb
231692ab723f92e912ec5d08c7229a67efa8a93cd21c37ef0ba92b1fcb246429  rskj_0.5.0_xenial_amd64.deb
5def0c0ab456d5a9be7dbe262213808f024544b2f04b1d2a802c65bc8ca82bda  rskj_0.5.0_xenial_i386.deb
48c7993d8d3f8396be54c3572736706a7f6277efe1bf98894b30e7c2165ddd20  rskj_0.5.0_bionic_amd64.deb
0601a5bbe525448dffc75b723f6f36b665f547b6d81bc62ea5d59402738c1715  rskj_0.5.0_bionic_i386.deb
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
