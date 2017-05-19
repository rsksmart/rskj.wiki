Next step to create our own contracts is to run a RSK node and publish our contracts there.
In order to do that we need to download RskJ from [here](https://github.com/rsksmart/rskj) and ensure the security chain of the downloaded source code as explained [here](https://github.com/rsksmart/rskj/wiki/Ensure-security-chain-of-RskJ-source-code).

Once we have the code we need to compile and run it, to do that we can use the command line or IntelliJ IDEA.

## Running RSK node using IntelliJ IDEA

Let's download [IntelliJ IDEA](https://www.jetbrains.com/idea/#chooseYourEdition)

Once IDEA is installed in your system you can procede to compile and run the node.

### Solidity compiler
We will need to compile our contracts, this task is done by using the [Solidity compiler](https://solidity.readthedocs.io/en/develop/installing-solidity.html#binary-packages), so first download the corresponding version of Solc from the [download page](https://github.com/ethereum/solidity/releases).
Download the compiler and remember the location, we need to configure this value in our node later.

*Windows:*
Check for JAVA_HOME environment variable to be set, JDK minimum required version is 8.


## Opening IDEA

After opening IDEA we need to load the RskJ project, this can be done by using the *Import project* option in IDEA
To do that follow the next steps:

- Go to *File* -> *New* -> *Project from Existing Sources...*
- Browse the RskJ code and select *Import project from external model* -> *Gradle*
- Within the dialog select *Use default gradle wrapper* and then press *Finish*.

![img](img/howToInstallAndRun/IdeaRskJWelcome.png)


## IDEA Run/Build configuration

We need to create a new configuration profile to run the node from IDEA.
Part of the configuration information that needs to be provided is related to the node itself, you can find a sample configuration file on: /classes/production/rskj-core/config/rsk-sample.conf. Some settings need to be initialized and you can learn to do that here.
Next step is to create a new configuration profile on IDEA, that can be done by clicking on *Run* -> *Edit Configurations* or as shown in the following picture:

![img](img/howToInstallAndRun/EditConfigs.png)

Then set the diferent options like that:

![img](img/idea%20configuration.png)

- Main Class: co.rsk.Start
- VM Options: -Drsk.conf.file=F:\Code\RSK\utilities-master\utilities-master\configs\node1.conf
- Program arguments: -rpc
- Working directory: F:\Code\RSK\rootstockJ
- Use classpath of module: rskj-core_main

## Configuring node

As you can see the VM Options targets the directory where the node1.conf file is localted, this file contains configuration details from our node.
Open this file and change the location for Solidity compiler with yours 

```` solc.path = "F:/Code/RSK/solidity-windows" ````

## Running the node

We are ready to run the node using IDEA, just press the *start* button at the right of the configuration we've just created

![img](img/run%20node.png)

If everything is correct you should see the debug information like that
![img](img/node%20running.png)

Congratulations! you're running a local RSK node!

## Running your own *miner* local network

In the previous steps we configured a single node, this is great but not very useful, in order to mine and publish contracts we will need more than one single node, fortunately we can run 3 nodes very easy from IDEA.

Like we did in the *RSK* configuration we created for IDEA we just follow the same process three times for that we will the the configuration files locates at utilities/config path from the *utilities* repo we downloaded before.

- \utilities\configs\miner1.conf
- \utilities\configs\miner2.conf
- \utilities\configs\miner3.conf

just set the value of *VM options* param in IDEA configuration to target each file a new configuration, don't forget to check the configuration value for Solidity compiler like we did before
````
solc.path
````

Copy the existing *RSK* configuration

![img](/img/copyideaconfiguration.png)

Change the *VM options* for the first miner node

![img](/img/miner1config.png)

change the configuration name, the repeat the process for the other two configurations, then your're done.

### Running miners

We have now 3 different configurations for different miners, now the funny part, let's run our local RSK Smart network.
Go to *Run configuration* button again and start all the miners configuration one after the other

![img](/img/runningminer1.png)


## Checking the local network using the monitor

With the monitor [app running](monitorapp.md), go to the Internet browser and navigate to http://localhost:3000

If everything is correct you will see 3 nodes running like this

By default the *Monitor app* is connect to port 4444 this is the default port for miner 1, you can change this value to connect to any other of the miners

 - Miner 1: 4444
 - Miner 2: 4445
 - Miner 3: 4446





## Building from the command line


```` gradlew build shadow -x test ````

- After building run ```` co.rsk.Start ````









