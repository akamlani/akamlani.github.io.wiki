#### Apache Hadoop Configuration
This is the default given apache configuration setup for [single-node](http://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-common/SingleCluster.html) and [cluster](http://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-common/ClusterSetup.html) setup.  We will run in a pseudo-distributed mode for single cluster, as standalone mode (1 datanode, 1 jobtracker) adds little value.

##### Single-Node
- Copy installation scripts from local pc to remote ip
  ```script
  scp apachehadoop_createuser.sh ubuntu@<ip address>:/home/ubuntu/scripts
  scp apachehadoop_install.sh ubuntu@<ip address>:/home/ubuntu/scripts
  scp scripts/* ubuntu@192.168.2.3:/home/ubuntu/scripts
  scp hadoop-2.7.1.tar.gz ubuntu@192.168.2.3:/home/ubuntu/scripts
  ```

  Execute Scripts Separately: .\apachehadoop_createuser.sh, .\apachehadoop_install.sh
- Modified Scripts
  * (etc/hadoop/hadoop-env.sh)
    ```script 
    export HADOOP_HEAPSIZE=500
    export HADOOP_NAMENODE_INIT_HEAPSIZE="500"
    export HADOOP_DATANODE_OPTS="-Dhadoop.security.logger=ERROR,RFAS $HADOOP_DATANODE_OPTS -client"
    ```

  * Configuration Files (as listed, no previous configuration)

- Resources
  * [Single Node vs Distributed](http://stackoverflow.com/questions/23435333/what-is-the-difference-between-single-node-pseudo-distributed-mode-in-hadoop)
- Open Actions
  * Disable IPv6