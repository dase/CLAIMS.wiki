Preparation environments: 64-bit machine, CentOS operating system, gcc-g++ 4.7.1 above.

##0. Add user in your machine
We use 3 nodes(node1:10.11.1.190, node2:10.11.1.191, node3:10.11.1.192) to construct a cluster, in each of the three nodes:
```
[root@node1 ~]$useradd claims
[root@node1 ~]$passwd claims
```
##1. Install hadoop
We use C++ api of hadoop distributed file system to get the source data. So you must refer to this [documents](http://wiki.apache.org/hadoop/#Setting_up_a_Hadoop_Cluster) to install Hadoop, from Hadoop homepage. Note that you must use claims user.

##2. Install third party library

### 2.0 install numa library
```
yum install numa(under root in the network environment)
```

### 2.1 install boost library
We use several boost libraries to help to implement serialization of execution query tree, date_time data type etc. Download boost1.53.0 from the [homepage](http://sourceforge.net/projects/boost/files/boost/1.53.0/). Please put it in supports/ dir, and set it in ~/.bashrc as follows:
```
[claims@node1 supports]$ export BOOST_HOME=/home/claims/supports/boost_1_53_0
[claims@node1 supports]$ source ~/.bashrc
[claims@node1 supports]$ cd boost_1_53_0
[claims@node1 boost_1_53_0]$ ./bootstrap.sh --with-libraries=serialization,system,date_time
[claims@node1 boost_1_53_0]$ ./bjam
```

### 2.2 install xs library
XS is a socket library which will be used by C++ actor library Theron. Please move the libxs-1.2.0.tar.gz from thirdparty into supports/, and do the following steps:
```
[claims@node1 supports]$ tar zxvf libxs-1.2.0.tar.gz
[claims@node1 supports]$ cd libxs-1.2.0
[claims@node1 supports]$ ./configure
[claims@node1 libxs-1.2.0]$ make check
[claims@node1 libxs-1.2.0]$ su
[root@node1 libxs-1.2.0]$ make install
[root@node1 libxs-1.2.0]$ ldconfig
```

### 2.3 install theron library
Please move the Theron-5.01.01.zip into supports/ dir, Theron is a high performance C++ actor library, we only use it to send the query execution tree, and set it in ~/.bashrc as follows: 
```
[claims@node1 supports]$ export THERON_HOME=/home/claims/supports/Theron-5.01.01
[claims@node1 supports]$ source ~/.bashrc
[claims@node1 supports]$ cd Theron-5.01.01
[claims@node1 Theron-5.01.01]$ make xs=on mode=debug (no worries if you met a error)
```

### 2.4 install libconfig library
Please move the libconfig-1.4.9 from thirdparty into supports/, libconfig is a library which will be used to parse configuration file, and do the following steps:
```
[claims@node1 supports]$ cd libconfig-1.4.9
[claims@node1 libconfig-1.4.9]$ ./configure
[claims@node1 libconfig-1.4.9]$ make
[claims@node1 libconfig-1.4.9]$ sudo make install
```

### 2.5 install gtest library
Please move the gtest into supports/ dir, we use the gtest framework to test claims, and set it in ~/.bashrc as follows: 
```
[claims@node1 supports]$ export GTEST_HOME=/home/claims/supports/gtest-1.7.0
[claims@node1 supports]$ source ~/.bashrc
[claims@node1~]$ cd gtest-1.7.0
[claims@node1 gtest-1.7.0]$ g++ -isystem include -I./ -pthread -c src/gtest-all.cc
[claims@node1 gtest-1.7.0]$ ar -rv libgtest.a gtest-all.o
```

##3. Install claims
### 3.0 configure the config file
copy config.template to config. and configure the config file according to your machine.

### 3.1 install claims
We use automake build system to build claims, if you have PR to submit, please refer to the following steps. But before you must successfully run the all tests. Enter the main dir of claims, and do the following steps:
```
[claims@node1 Claims]$ .build.sh init
[claims@node1 Claims]$ .configure --prefix=/home/claims/claims/Claims/install/
[claims@node1 Claims]$ make
[claims@node1 Claims]$ make install
```
### 3.2 set environment
You must set up all relevant environment parameter, and set it in ~/.bashrc as follows:
```
[claims@node1 Claims]$ export CLAIMS_HOME=/home/claims/claims/Claims
[claims@node1 Claims]$ export PATH=$CLAIMS_HOME/install/bin:$PATH
[claims@node1 Claims]$ export LD_LIBRARY_PATH=$HADOOP_HOME/c++/Linux-amd64-64/lib:$BOOST_HOME/stage/lib:$JAVA_HOME/jre/lib/amd64/server:/usr/local/lib
```

##4. Run the first query


##5. Appendix
### 5.0 ~/.bashrc file under claims user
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

### 5.1 config file
```
#local IP address
ip = "10.11.1.195";
 
#port range
PortManager:
{
    start = 19000;
    end   = 19500;
}
 
#IP address and port in master node
coordinator:
{
    ip="10.11.1.195"
    port="11001"
}
 
#data dir in hdfs
data="/home/claims/data/"
 
#master node of hdfs
hdfs_master_ip="10.11.1.190"
 
#master node port of hdfs
hdfs_master_port=9000
 
#max parallelism degree of single machine 
max_degree_of_parallelism=1
 
#initial parallelism degree of single machine
initial_degree_of_parallelism=1
 
expander_adaptivity_check_frequency=1000
 
enable_expander_adaptivity=0
```

## Notation:
If you have any questions, welcome to start a issue about your problem on Claims github homepage, we are very appreciate that.