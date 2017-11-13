In order to compile the code and run it, you will need to:
- Install [Java 8 JDK](https://docs.oracle.com/javase/8/docs/technotes/guides/install/install_overview.html). (if you are using Windows remember that [JAVA_HOME](https://docs.oracle.com/cd/E19509-01/820-3208/inst_cli_jdk_javahome_t/) environment variable needs to be set).
- Clone RskJ [source code](https://github.com/rsksmart/rskj).
- Ensure the [security chain](https://github.com/rsksmart/rskj/wiki/Ensure-security-chain-of-RskJ-source-code) of the downloaded source code.

## Compile RSK node from command line

From the root directory where the code was downloaded execute:

```bash
./gradlew build shadow -x test 
```
You can found the generated Fat JAR in ```rskj-core/build/libs/```.