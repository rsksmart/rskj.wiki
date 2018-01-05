# How to set the node specific configurations:

First thing is to get the privateKey and the nodeId using one of the following methods:
* [If you are using a FATJAR installation](#from-the-fatjar)
* [If you are using the source code directly](#from-the-source-code)

Next configure your remaining values (other-values-to-configure)[here].

# From the FATJAR

## Preconditions
* Have java installed
* Have the FATJAR for rsk generated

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

# From the source code

## Preconditions
* Have java-sdk installed
* Have a java IDE (intellij used in the screenshots)

Execute the **GenNodeKeyId** utility in this way:
- Open `java/co.rsk/GenNodeKeyId` file
- Right click over the name of the class 
- Select the `Run 'GenNodeKeyId.main()'`

![ExecuteGenNodeKeyId](img/howToInitalizeRSKNodeConf/ExecuteGenNodeKeyId.png)

The result printed on std output should be like this: 

![ExecuteGenNodeKeyIdResult](img/howToInitalizeRSKNodeConf/ExecuteGenNodeKeyIdResult.png)

You can use the generated values to replace in the config file:

* `<NODE_ID>` with the generated `nodeId`

* `<PRIVATE_KEY>` with the generated `privateKey`

# Other values to configure

* `<DATABASE_PATH>` should be replaced with the path to the directory where the database will be stored.

* `<SOLC_PATH>` should be replaced with the path to the solidity compiler binary. If you don't have one compiler installed, you can point it to a dummy executable file (ex /bin/false)

