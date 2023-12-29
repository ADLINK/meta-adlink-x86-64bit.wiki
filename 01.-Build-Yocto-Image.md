This section explains the steps required to setup a Yocto build environment.



####   1. Recommended Hardware

To setup the build environment for Yocto image creation, a Linux host with the following configuration is recommended. A host machine with adequate processing power and disk space is ideal as the packages can run several GBs in size and the build can take a lot of time.

- Intel Core-i5 processor (>= 4 cores)
- 8 GB RAM
- 1 TB disk space
- High speed network connectivity
- OS: Ubuntu 18.04 LTS




#### 2. Build Environment Setup

Please issue the following commands for installing the tools to build Yocto BSP.

```shell
$ sudo apt-get install -y --no-install-recommends \
 gawk wget git-core diffstat unzip texinfo gcc-multilib build-essential \
 chrpath socat libsdl1.2-dev xterm make \
 xsltproc docbook-utils fop dblatex xmlto \
 autoconf automake libtool libglib2.0-dev nfs-common xutils-dev cpio
```

Note:

- Please do NOT use “root” to build BSP. It can cause unpredictable errors.
- Please do NOT name your folder with blanks in your build path.


##### Additional **"Google repo"** packages is required to be installed on your host

```shell
$ mkdir ~/bin (this step may not be needed if the bin folder already exists)
$ curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
$ chmod a+x ~/bin/repo
$ export PATH=${PATH}:~/bin
```


  

####  3. Setup the environment to build

##### 3.1 Before fetch the source, please make sure that git is set up properly with the commands below

```shell
$ git config --global user.name "Your Name"
$ git config --global user.email "Your Email"
$ git config --list
```

##### 3.2 please create the working directory

```shell
$ mkdir work-dir
$ cd work-dir
```

##### 3.3 Start to download the source with the command below. Please choose the configuration & branch you would like to build
  * **ADLINK Kirkstone COMExpress/COM-HPC-SIDH/ElkhartLake  & SMARC**

```shell
$ repo init -u https://github.com/ADLINK/adlink-manifest -b intel-yocto-kirkstone -m adlink-x86-bit_v1.0.xml
$ repo sync
```

  * **ADLINK hardknott COMExpress ElkhartLake**

```shell
$ repo init -u https://github.com/ADLINK/adlink-manifest -b intel-yocto-hardknott -m adlink-cexpress-el_v1.0.xml
$ repo sync
```

  * **ADLINK dunfell COMExpress ElkhartLake & Denverton-NS**

```shell
$ repo init -u https://github.com/ADLINK/adlink-manifest -b intel-yocto-dunfell -m adlink-cexpress-el_v1.0.xml
$ repo sync
```

  * **MAINLINE dunfell SmartPanel ApolloLake**

```shell
$ repo init -u https://github.com/ADLINK/adlink-manifest -b intel-yocto-dunfell -m adlink-smartpanel_v1.0.xml
$ repo sync
```

  * **ADLINK zeus COMExpress & SMARC**

```shell
$ repo init -u https://github.com/ADLINK/adlink-manifest -b intel-yocto-zeus -m adlink-cexpress_v1.0.xml
$ repo sync
```

  * **ADLINK sumo COMExpress**

```shell
$ repo init -u https://github.com/ADLINK/adlink-manifest -b intel-yocto-sumo -m adlink-cexpress_v1.0.xml
$ repo sync
```


##### 3.4 To set up the building environment

Please choose the module you would like to build:
  * **ADLINK Kirkstone COMExpress/COM-HPC-SIDH/ElkhartLake  & Smarc**

```shell
    $ CONF=adlink source adlink-intel-setup-release.sh build-dir
```
  * **ADLINK dunfell COMExpress ElkhartLake & Denverton-NS**

```shell
    $ CONF=adlink source adlink-intel-setup-release.sh build-dir
```

  * **MAINLINE dunfell SmartPanel ApolloLake**

```shell
    $ CONF=mainline source adlink-intel-setup-release.sh build-dir
```

  * **ADLINK zeus COMExpress & SMARC**
```shell
    $ TEMPLATECONF=$PWD/meta-adlink-x86-64bit/conf/adlink-conf
    $ source poky/oe-init-build-env build-dir
```

  * **ADLINK sumo COMExpress**
```shell
    $ TEMPLATECONF=$PWD/meta-adlink-x86-64bit/conf/adlink-conf
    $ source poky/oe-init-build-env build-dir
```

**NOTE**: Please Accept the EULA agreement by pressing ‘q’ and then ‘y’ when it prompts.


| **Branch & Commit ID**                                       |
| ------------------------------------------------------------ |
| [Kirkstone](https://github.com/ADLINK/meta-adlink-x86-64bit/tree/kirkstone) |
| [dunfell](https://github.com/ADLINK/meta-adlink-x86-64bit/tree/dunfell#dunfell-branch-details) |
| [zeus](https://github.com/ADLINK/meta-adlink-x86-64bit/tree/zeus#zeus-branch-details) |
| [sumo](https://github.com/ADLINK/meta-adlink-x86-64bit/tree/sumo#this-layer-depends-on-following-layers) |



#### 4. Build the Image 

Choose the image recipe with the supported hardware

| x86_64 module Name                                           | Yocto branch | bitbake command                      |
| :----------------------------------------------------------- | :----------- | :----------------------------------- |
| COMExpress ElkhartLake   & Smarc + Xfce desktop (GUI)        | Kirkstone    | ```$ bitbake core-image-xfce```      |
| COMExpress ElkhardLake + x11 desktop (GUI)                   | hardknott    | ```$ bitbake core-image-xfce```      |
| COMExpress ElkhardLake & Denverton-NS + x11 desktop (GUI)                   | dunfell      | ```$ bitbake core-image-xfce```      |
| COMExpress ElkhardLake & Denverton-NS + console (CLI)                       | dunfell      | ```$ bitbake core-image-mini-sema``` |
| SmartPanel ApolloLake + wayland weston desktop (GUI)         | dunfell      | ```$ bitbake core-image-weston```    |

After the build is complete, disk images will be located at `work-dir/build-dir/tmp/deploy/image/intel-corei7-64/`
