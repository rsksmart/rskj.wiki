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
The RskJ Ubuntu Package for [Bamboo 0.4.3](https://github.com/rsksmart/rskj/releases) can also be [downloaded](https://launchpad.net/~rsksmart/+archive/ubuntu/rskj/+packages). 

If so, you should first install `openjdk-8-jre` or `oracle-java8-installer`.

Once Java is installed, move to the directory where you have the .deb file and run:
```bash
$ dpkg -i rskj_0.4.3~yourUbuntuVersionName_amd64.deb
```

The packages SHA256 are:
```bash
351057c701d66ae2bf3e1debb333249d780897069598d71774e5a3c1e833819e  rskj_0.4.3_trusty_amd64.deb
7885d0551d1b2b28978f92f3737bfedde62f116f22cff13b2253059d3fbd1179  rskj_0.4.3_trusty_i386.deb
c5f4437a9f5285625bc02880a80842218e9af8a088d85c62e5c006c824324f0b  rskj_0.4.3_xenial_amd64.deb
3245d6de531857bf56d94d89a0ec780ae13cb1d3dc36e48137b919825eae271a  rskj_0.4.3_xenial_i386.deb
dff761447218b513502d8373ec88cc52f8cc79deb8584f8a4bd1ade13ae1bd87  rskj_0.4.3_artful_amd64.deb
9f78046a13e7e258676f797979ab4775fb0baca8c02d66afdc8df2d1e35b664a  rskj_0.4.3_artful_i386.deb
1ad27156e28fa1db0c64e654d761255a2db416ff64f2221d64f5e7c020b8d91e  rskj_0.4.3_bionic_amd64.deb
412776bf5ce1c1e8c3e85ffc5b593eeafc92f359d48a7539e67617516aa8c172  rskj_0.4.3_bionic_i386.deb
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
