Following the instructions below you will install and run the RSK node and it will work connected to **RSK MainNet** (by default).

Then, you can:
- [Switch from MainNet to TestNet](Switch-your-MainNet-RSK-node-to-TestNet)
- [Get your Standalone (RegTest) node](Get-your-Standalone-RSK-Node-(RegTest))


## Install the node using RskJ Fat (or Uber) JAR

The Fat JAR or Uber JAR can be [downloaded](https://github.com/rsksmart/rskj/releases) or compiled (in a [reproducible way](https://github.com/rsksmart/rskj/wiki/Reproducible-Build) or [not](https://github.com/rsksmart/rskj/wiki/Compile-and-run-a-RSK-node-locally)).

Once you have the JAR, you should install the [Solidity Compiler](https://github.com/rsksmart/rskj/wiki/Install-Solidity-compiler) and the [Java 8 JDK](https://www.java.com/es/download/).

Also you should download the node [config file](https://github.com/rsksmart/artifacts/blob/master/rskj-ubuntu-installer/config/mainnet.conf).

Next step is to complete your configuration by generating your node keys and identifiers.
Type this command on terminal: 
```bash
$ java -cp <PATH-TO-THE-RSKJ-FATJAR> co.rsk.GenNodeKeyId
```

- Replace `<PATH-TO-THE-RSKJ-FATJAR>` with your path to the jar file. As an example: `C:/RskjCode/rskj-core-0.4.0-BAMBOO-all.jar`

It creates an unique identifier for the node and generates a valid key to be used:

```bash
{
   "privateKey": "47e50ddc101094b1a078c52507fb65d5a30cf492a69d1520e2b2a7de40c6a3ad",
   "publicKey": "0477a96a97e274113fd4519b01fa968b5706f3d2b5e70fa7a4b6c2fa09a1c6cddeca837419ba4874767cb533601f3f601976f871bc1287c35aef24e10d47254481",
   "address": "6512be26a5f9bb9fc1badbf8274d9121b7a8c296",
   "nodeId": "77a96a97e274113fd4519b01fa968b5706f3d2b5e70fa7a4b6c2fa09a1c6cddeca837419ba4874767cb533601f3f601976f871bc1287c35aef24e10d47254481"
}
```
You can use the generated values to replace in the **config file**:

* `<NODE_ID>` with the generated `nodeId`
* `<PRIVATE_KEY>` with the generated `privateKey`

Other values that should be configured are:
* `<DATABASE_PATH>` should be replaced with the path to the directory where the database will be stored.
* `<SOLC_PATH>` should be replaced with the path to the Solidity Compiler binary. If you don't have it installed, you can point to a dummy executable file (example: `/bin/false`).

When everything is configured, you can run the node by executing:
```bash
$ java -Drsk.conf.file=<PATH-TO-THE-CONFIG-FILE> -cp <PATH-TO-THE-RSKJ-FATJAR> co.rsk.Start 
```

- Replace `<PATH-TO-THE-CONFIG-FILE>` with your path to the config file. As an example: `C:/RskjCode/rsk-sample.conf`
- Replace `<PATH-TO-THE-RSKJ-FATJAR>` with your path to the jar file. As an example: `C:/RskjCode/rskj-core-0.4.0-BAMBOO-all.jar`


# Any problems?
We hope our [Troubleshooting section](Troubleshooting) can help you!

