Preparation environments: 64-bit machine, CentOS operating system, gcc-g++ 4.7.1 above.

##0. Add user in your machine
We use 3 nodes to construct a cluster, for example, here we use:

node1(10.11.1.190)

node2(10.11.1.191)

node3(10.11.1.192)

in each of the three nodes:

```
[root@node1 ~]$useradd claims
[root@node1 ~]$passwd claims
```
##1. Install hadoop

##2. Install third party library

### 2.0 install numa library
```
yum install numa(under root in the network environment)
```

### 2.1 install boost library
Download boost1.53.0 from the [homepage](http://sourceforge.net/projects/boost/files/boost/1.53.0/). Please put it in supports/ dir, and set it in ~/.bashrc as follows:
```
[claims@node1 supports]$ export BOOST_HOME=/home/claims/supports/boost_1_53_0
[claims@node1 supports]$ source ~/.bashrc
[claims@node1 supports]$ cd boost_1_53_0
[claims@node1 boost_1_53_0]$ ./bootstrap.sh --with-libraries=serialization,system date_time
[claims@node1 boost_1_53_0]$ ./bjam
```

### 2.2 install xs library
Move the libxs-1.2.0.tar.gz from thirdparty into supports/, and do the following steps:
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
Move the Theron-5.01.01.zip into supports/ dir, and set it in ~/.bashrc as follows: 
```
[claims@node1 supports]$ export THERON_HOME=/home/claims/supports/Theron-5.01.01
[claims@node1 supports]$ source ~/.bashrc
[claims@node1 supports]$ cd Theron-5.01.01
[claims@node1 Theron-5.01.01]$ make xs=on mode=debug (no worries if you met a error)
```

### 2.4 install libconfig library
Move the libconfig-1.4.9 from thirdparty into supports/, and do the following steps:
```
[claims@node1 supports]$ cd libconfig-1.4.9
[claims@node1 libconfig-1.4.9]$ ./configure
[claims@node1 libconfig-1.4.9]$ make
[claims@node1 libconfig-1.4.9]$ sudo make install
```

### 2.5 install gtest library
Move the gtest into supports/ dir, and set it in ~/.bashrc as follows: 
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
enter the main dir of claims, and do the following steps:
```
[claims@node1 Claims]$ .build.sh init
[claims@node1 Claims]$ .configure --prefix=/home/claims/claims/Claims/install/
[claims@node1 Claims]$ make
[claims@node1 Claims]$ make install
```
### 3.2 set environment
and set it in ~/.bashrc as follows:
```
[claims@node1 Claims]$ export CLAIMS_HOME=/home/claims/claims/Claims
[claims@node1 Claims]$ export PATH=$CLAIMS_HOME/install/bin:$PATH
[claims@node1 Claims]$ export LD_LIBRARY_PATH=$HADOOP_HOME/c++/Linux-amd64-64/lib:$BOOST_HOME/stage/lib:$JAVA_HOME/jre/lib/amd64/server:/usr/local/lib
```

##4. Run the first query

##5. Appendix