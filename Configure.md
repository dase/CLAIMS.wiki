CLAIMS runs on clusters of shared-nothing servers, where each server hosts a single CLAIMS instance. One instance actors as the mater, while others are slavers. On each of the server, follow the instructions below to install and execute CLAIMS. Without otherwise specification, the operators on the master node and the slave nodes are the same (This allow you to use tools like [cssh](http://cssh.sourceforge.net) to facilitate your work).

### 1.  ~/.bashrc file under claims user
you can refer to this file.
```
# .bashrc
# Source global definitions
if [ -f /etc/bashrc ]; then
	. /etc/bashrc
Fi
 
# User specific aliases and functions
#set java
export JAVA_HOME=/home/claims/java/jdk1.7.0_45
export PATH=$JAVA_HOME/bin:$JRE_HOME/bin:$PATH
export JRE_HOME=/home/claims/java/jdk1.7.0_45/jre
export CLASSPATH=.:$JAVA_HOME/lib:$JRE_HOME/lib:$CLASSPATH
#set hadoop
export HADOOP_HOME=/home/claims/hadoop/hadoop-1.0.3
export PATH=$HADOOP_HOME/bin:$PATH
export CLASSPATH=$HADOOP_HOME/lib/:$CLASSPATH
 
#set THERON
export THERON_HOME=/home/claims/supports/Theron-5.01.01
 
#set gtest
export GTEST_HOME=/home/claims/supports/gtest-1.7.0
 
#set BOOST
export BOOST_HOME=/home/claims/supports/boost_1_53_0
 
#set so
export LD_LIBRARY_PATH= $HADOOP_HOME/c++/Linux-amd64-64/lib: $BOOST_HOME/stage/lib:$JAVA_HOME/jre/lib/amd64/server:/usr/local/lib
 
#set claims
export CLAIMS_HOME=/home/claims/claims/Claims/
export PATH=$CLAIMS_HOME/install/bin/:$PATH
 
#set classpath
for i in $HADOOP_HOME/*.jar
do
    CLASSPATH=$CLASSPATH:$i
done
for i in $HADOOP_HOME/lib/*.jar
do
     CLASSPATH=$CLASSPATH:$i
done
```

### 2. config file
```
#local node ip
ip = "127.0.0.1";

#port range
PortManager:
{
    start = 19000;
    end   = 19500;
}

#the ip and port of master
coordinator:
{
    ip="127.0.0.1"
    port="11001"
}

#this node is master (master=1) of not (master=0)
master=1

client_listener_port = 10000

#the path for data and catalog
data="Your Path"

hdfs_master_ip="127.0.0.1"
hdfs_master_port=9000

#max degree of parallelism of this node
max_degree_of_parallelism=4

#initial degree of parallelism of this node
initial_degree_of_parallelism=1

expander_adaptivity_check_frequency=5000

enable_expander_adaptivity=0

#pipelined exchange or materialized 
pipelined_exchange=1

#run at local node or Hdfs
local_disk_mode=1

scan_batch=100

#enable llvm codegen or not
enable_codegen=0

```

## Notation:
If you have any questions, welcome to start a issue about your problem on Claims github homepage, we are very appreciate that.