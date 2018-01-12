RSK node comes with [sample configuration files](https://github.com/rsksmart/artifacts/tree/master/rskj-ubuntu-installer/config) for MainNet, TestNet and RegTest. 

There are some tags in the `config file` that you have to initialize:
- Replace `<DATABASE_PATH>` with the path to the directory where the database will be stored.
- Replace `<SOLC_PATH>` with the path where the Solidity compiler is installed. [Here](https://github.com/rsksmart/rskj/wiki/Install-Solidity-compiler) you can learn how to install it.
- To replace `<PRIVATE_KEY>` and `<NODE_ID>` you need to execute the **GenNodeKeyId** utility. It can be done [using the JAR file](#run-gennodekeyid-using-the-jar) or [using the RskJ code and IntelliJ IDE](#run-gennodekeyid-using-the-rskj-code-and-intellij-ide). 

### Run GenNodeKeyId using the JAR
If you don't have the release JAR, you can [download it](https://github.com/rsksmart/rskj/releases).
Type this command on terminal:
```bash 
$ java -cp <PATH-TO-THE-RSKJ-FATJAR> co.rsk.GenNodeKeyId
```
- Replace `<PATH-TO-THE-RSKJ-FATJAR>` with your path to the jar file. As an example: `C:/RskjCode/rskj-core-0.4.0-BAMBOO-all.jar`

The result should be like this:
![ExecuteGenNodeKeyIdResult](img/howToInitalizeRSKNodeConf/ExecuteGenNodeKeyIdResult.png)

### Run GenNodeKeyId using the RskJ code and IntelliJ IDE
- Open `java/co.rsk/GenNodeKeyId` file
- Right click over the name of the class inside the file
- Select the `Run 'GenNodeKeyId.main()'`

![ExecuteGenNodeKeyId](img/howToInitalizeRSKNodeConf/ExecuteGenNodeKeyId.png)

- The result printed on std output should be like this: 

![ExecuteGenNodeKeyIdResult](img/howToInitalizeRSKNodeConf/ExecuteGenNodeKeyIdResult.png)



