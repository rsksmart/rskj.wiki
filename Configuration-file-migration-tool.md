This is a simple program that makes it easier to upgrade configuration file. It changes keys but not values. Follow hereby instructions:

### 1. Upgrade your node
- Using intalled node: Install and run the latest RSK node  [here](https://github.com/rsksmart/rskj/wiki/Install-RskJ-and-join-the-RSK-Bamboo-Mainnet-Beta).
- Using compiled node: Compile RSKJ code. Click [here](https://github.com/rsksmart/rskj/wiki/Compile-and-run-a-RSK-node-locally) for further information.

### 2. Download migration file

| From version | To version | `migration.properties` |
| - | - | - |
| v0.4.0 or earlier | v0.4.1 | [LINK](https://github.com/rsksmart/artifacts/blob/master/migrations/0.4.1/migration.properties) |

You can also create your own migration file. 

### 3. Run tool
This must be invoked with:
```
java -cp [jar] co.rsk.cli.config.MigrationTool -i original.config -m migration.properties [-o output.config] [--replace]
```
`migration.properties` is a [properties](https://docs.oracle.com/cd/E23095_01/Platform.93/ATGProgGuide/html/s0204propertiesfileformat01.html) file which describes the mapping between the old and the new configuration. For example:
```
bind.address = bind_address
```
You don't need to specify an output file, a new file will be created in the same location as the *previous config file* appending a *.new* suffix. This behavior can be overridden by a `-o` option or with `--replace` which will overwrite the original file (use this one with caution).
If you want to add a new key, you could add the prefix *[new]* and the value. As an example:
```
[new]rpc.host = ["localhost"]
```

### 4. Rename new configuration file
If newly created file containes *.new* suffix, rename it and restart node.
