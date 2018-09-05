Gradle building
===============

*Setup instructions for gradle build in docker container.*

This is a deterministic build process used to build RSK node JAR file. It provides a way to be reasonable sure that the JAR is built from GitHub RskJ repository. It also makes sure that the same tested dependencies are used and statically built into the executable.

It's strongly suggested to follow the steps by yourself to avoid any kind of contamination in the process.

Table of Contents
-----------------
- [Install Docker](#install-docker)
- [Build the environment docker container](#build-container)
- [Run Build](#run-build)
- [Check Results](#check-results)

Install Docker
--------------
Depending on your OS, you can install Docker following the official Docker guide:

- [Mac](https://docs.docker.com/docker-for-mac/install/)
- [Windows](https://docs.docker.com/docker-for-windows/install/)
- [Ubuntu](https://docs.docker.com/engine/installation/linux/ubuntu/)
- [CentOS](https://docs.docker.com/engine/installation/linux/centos/)
- [Fedora](https://docs.docker.com/engine/installation/linux/fedora/)
- [Debian](https://docs.docker.com/engine/installation/linux/debian/)
- [Others](https://docs.docker.com/engine/installation/#platform-support-matrix)

Build Container
---------------
Create a ```Dockerfile``` to setup the build environment

```Dockerfile
FROM ubuntu:16.04

RUN apt-get update -y && \
    apt-get install -y git curl gnupg-curl openjdk-8-jdk=8u181-b13-0ubuntu0.16.04.1 && \
    rm -rf /var/lib/apt/lists/* && \
    apt-get autoremove -y && \
    apt-get clean
```

If you are not familiar with Docker or the ```Dockerfile``` format: what this does is use the Ubuntu 16.04 base image and install ```git```, ```curl```, ```gnupg-curl``` and ```openjdk-8-jdk```, required for building RSK node. You will notice that ```openjdk-8-jdk``` has a fixed version numbers in order to avoid problems caused by newer packages upstream.

The next step is to create an actual image from this ```Dockerfile``` running the following command:
```bash
sudo docker build -t buildmachine . 
```

Run build
---------
To run the reproducible build in our reproducible environment you need a fresh cloned [RskJ repository](https://github.com/rsksmart/rskj) placed in the [RskJ wanted version](https://github.com/rsksmart/rskj/releases). 

As an example, to clone tag ORCHID-0.5.0:
```
git clone --branch ORCHID-0.5.0 https://github.com/rsksmart/rskj.git
```

Then place on the RskJ repository root directory run:

```bash
sudo docker run -v $(pwd):/rskj -w /rskj buildmachine:latest sh -c 'gpg --keyserver https://secchannel.rsk.co/release.asc --recv-keys 5DECF4415E3B8FA4 && gpg --finger 5DECF4415E3B8FA4 && gpg --verify SHA256SUMS.asc && sha256sum --check SHA256SUMS.asc && ./configure.sh && ./gradlew clean build -x test && sha256sum /rskj/rskj-core/build/libs/*'
```
> Note: if you are using Windows, replace `$(pwd) ` with ``/`pwd` ``.

This may take several minutes to complete. What is done is:
- Place in the RskJ repository root because we need Gradle and the project.
- ```-v $(pwd):/rskj``` mount our current directory to the ```/rskj``` directory in the container.
- ```-w /rskj``` sets ```/rskj``` as the working directory in the container.
- ```buildmachine:latest``` means that we use the lastest version with the tag buildmachine.
- Runs the [secure chain verification process](https://github.com/rsksmart/rskj/wiki/Ensure-security-chain-of-RskJ-source-code).
- Compile a reproducible RskJ node.
- `/gradlew clean build -x test` builds without running tests.

Check Results
-------------
After running the build process, a JAR file will be created in ```./rskj-core/build/libs/```

You can check the SHA256 sum of the result file and compare it to the one published by RSK for that version.
```bash
e85a791b70be0986baab8b5dfd1bd6edcdd03b8e5329d668ff71b645ed794fa4  /rskj/rskj-core/build/libs/rskj-core-0.5.0-ORCHID-all.jar
662d273d8efe400167032d5b0a6517bce83bde0b62f48aab2712a6f0fed7d259  /rskj/rskj-core/build/libs/rskj-core-0.5.0-ORCHID-sources.jar
f0c83a44c3857daa4d800de0bd15725eb1e6b6df0d0948e9065ed0a6085fe296  /rskj/rskj-core/build/libs/rskj-core-0.5.0-ORCHID.jar
ba0d0c886e01aff78ebf6fe9e6abdd10a4b63452b9afd811dc310046f1e1a2a4  /rskj/rskj-core/build/libs/rskj-core-0.5.0-ORCHID.pom

```

For SHA256 sum of older versions check the [releases page](https://github.com/rsksmart/rskj/releases).

If you check inside the JAR file, you will find that the dates of the files are the same as the version commit you are using.