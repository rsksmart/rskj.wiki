Here you have the steps to compile and run a RSK node on Windows. 

This page is organized in this way:

- [Pre-requisites](#pre-requisites)

- [Get the source code](#get-the-source-code)

- [Ensure the security chain](#ensure-the-security-chain)

- [Get external dependencies](#get-external-dependencies)

- [Compiling and running the node](#compiling-and-running-the-node)

- [UDP port configuration](#udp-port-configuration)

## Pre-requisites
First of all, you will need to install:


| Dependency        | Link           | Details|
| ------------- |:-------------:|:-------------:|
|Git for Windows|[Git](https://git-scm.com/download/win)| Command line tool|
|Java JDK 8 |  [Java 8 JDK](https://docs.oracle.com/javase/8/docs/technotes/guides/install/install_overview.html) |[JAVA_HOME](https://docs.oracle.com/cd/E19509-01/820-3208/inst_cli_jdk_javahome_t/) variable needs to be set.|
| IntelliJ IDEA |  [IntelliJ IDEA](https://www.jetbrains.com/idea/#chooseYourEdition) | Java IDE |


## Get the source code 
Using the installed command-line tool Git, you need to retrieve (or clone) the RskJ Github source code from [here](https://github.com/rsksmart/rskj).

Run this command on Git command line:
```
git clone --recursive https://github.com/rsksmart/rskj.git
```
*Note:* it is better to download the code into a short path, like `C:/RskjCode`. 


## Ensure the security chain
Ensure the security chain of the downloaded source code as explained [here](https://github.com/rsksmart/rskj/wiki/Ensure-security-chain-of-RskJ-source-code). 
Use Git Bash to run the commands on Windows.


## Get external dependencies
Now, you have to double click over the `configure.sh` file located in `rskj/` folder. It will install dependencies that the project need to compile, running over Git Bash (installed with Git for Windows -see [Pre-requisites](#pre-requisites)-).


## Compiling and running the node
After opening IDEA we need to load the RskJ project, this can be done by using the *Import project* option in IDEA.

To do that follow the next steps:

- Go to *File* -> *New* -> *Project from Existing Sources...*
- Browse in the RskJ downloaded code the file `rskj\build.gradle` and select it.
- Within the dialog select *Use default gradle wrapper* and then press *Finish*.

![img](https://github.com/rsksmart/rskj/wiki/img/howToInstallAndRun/IdeaRskJWelcome.png)


### IDEA Build/Run configuration

We need to create a new configuration profile to run the node from IDEA.
Part of the configuration information that needs to be provided is related to the node itself, you can find a sample configuration file on: /classes/production/rskj-core/config/rsk-sample.conf. Some settings need to be initialized and you can learn to do that [here](https://github.com/rsksmart/rskj/wiki/How-to-initialize-RSK-node-configuration-file-settings).

Next step is to create a new configuration profile on IDEA, that can be done by clicking on *Run* -> *Edit Configurations* or as shown in the following picture:

![img](https://github.com/rsksmart/rskj/wiki/img/howToInstallAndRun/EditConfigs.png)

Then set the options as shown below:

![img](https://github.com/rsksmart/rskj/wiki/img/howToInstallAndRun/AddNewConfig.png)

- Main Class: `co.rsk.Start`
- VM Options: `-Drsk.conf.file=/path/to/rsk-sample.conf`
- Working directory: `/path/to/code/rskJ`
- Use classpath of module: `rskj-core_main`
- JRE need to be set as: `Default (1.8 - SDK of 'rsk-core_main' module)`

*Note:*
- If it isn't configured the default JDK, you have to set it in: *File -> Project Structure*.
- If the IDE doesn't recognize the configuration options, open `rskj/rskj-core/build.gradle` and sync it from `Gradle` tab.

### Running the node

We are ready to run the node using IDEA, just press the *Start* button at the right of the configuration we've just created.

![img](https://github.com/rsksmart/rskj/wiki/img/howToInstallAndRun/Run.png)

If everything is OK you should see the debug information like that:

![img](https://github.com/rsksmart/rskj/wiki/img/howToInstallAndRun/Running.png)

And yes! Congratulations! Now you're running a local RSK node :)

### UDP port configuration

If you start the node and it doesn't do anything, there is a high chance you have a problem with the UDP port of the node.

The UDP port is configured with the conf file you have to provide to the app, specifically with the value `listen.port`. By default this port is configured to `5050`.
To check if that port is already taken by other application you can follow these steps:
* Open a cmd console and run `netstat -ano -p UDP | findstr :5050` (or replace 5050 with the port of your preference). 
You'll get a result with the process (if any) already using that port for UDP.
* with the process id you got (the value at the far right) run this command `tasklist /FI "PID eq processId-you-got"`.
This will let you know which application/service is using this port.

Please make sure the port of you preference is not taken by other application. If so, change the port in the config file.

