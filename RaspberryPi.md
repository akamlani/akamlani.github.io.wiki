- Minimal Requirements
  * [Hadoop Version 2.7.1](http://apache.mirrors.spacedump.net/hadoop/core/hadoop-2.7.1)
  * 8 GB MicroSD Card (not eMMC)
  * Ethernet Cable (Ethernet Port on PC or via USB-Ethernet or USB w/Ethernet Hub)
- Operating System Selections
  * Ubuntu Snappy
  * Windows IoT
- Setup
  * Insert SD Card
  * Power via Power Adapter or USB to PC (if using hub, it will connect to hub)
  * Connect Ethernet to PC or via Hub Bridge (if Ethernet in Hub, else USB to Ethernet required)
  * Turn on Internet Connection Sharing (ICS) if connected via Hub Bridge
- Hadoop Configuration
- Benchmarks

#### Operating Systems
##### Ubuntu Snappy
* Download [image](https://developer.ubuntu.com/en/snappy/start/#snappy-raspi2)
* Extract and Burn SD Image (Mac Instructions here, N=disk number)
```shell
diskutil list
diskutil unmountDisk /dev/diskN
xzcat ubuntu-15.04-snappy-armhf-rpi2.img.xz | sudo dd of=/dev/diskN bs=32m
sync
```
* Connect devices to PC as listed in Setup Procedure
* Find the ip address of the device (if not known), using output from initial bridge list
```shell
ifconfig -a
nmap -sP [ip address]/24 
```
* Default Login: ssh ubuntu@[ip address found]

##### Windows IOT
* Microsoft’s FFU image files require specific Windows file handling software.  An alternative would be to manually convert the FFU image format to a raw image format.
* Download [Windows 10 IOT Image](http://ms-iot.github.io/content/en-US/Downloads.htm)
* Resources
  * https://dev.windows.com/en-us/iot
  * http://ms-iot.github.io/content/en-US/GetStarted.htm
  * https://www.raspberrypi.org/blog/windows-10-for-iot/

#### Apache Hadoop Configuration
This is the default given apache configuration setup for [single-node](http://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-common/SingleCluster.html) and [cluster](http://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-common/ClusterSetup.html) setup.  We will run in a pseudo-distributed mode for single cluster, as standalone mode (1 datanode, 1 jobtracker) adds little value.

# http://stackoverflow.com/questions/23435333/what-is-the-difference-between-single-node-pseudo-distributed-mode-in-hadoop