Preparation environments: 64-bit machine, CentOS operating system, gcc-g++ 4.7.1 above.

##0. Add user in your machine
We use 3 nodes to construct a cluster, for example, here we use:

node1(10.11.1.190)

node2(10.11.1.191)

node3(10.11.1.192)

in each of the three nodes:

```
[claims@node1 /]$useradd claims
[claims@node1 /]$passwd claims

```
##1. Install hadoop

##2. Install third party library

### 2.1 install numa library
```
yum install numa(under root in the network environment)
```

### 2.2 install boost library
Download boost1.53.0 from the [homepage](http://sourceforge.net/projects/boost/files/boost/1.53.0/). Please put it in supports/ dir, and set it in ~/.bashrc as follows:
```
[claims@node1 supports]$export BOOST_HOME=/home/claims/supports/boost_1_53_0
[claims@node1 supports]$cd boost_1_53_0
[claims@node1 boost_1_53_0]$./bootstrap.sh --with-libraries=serialization,system date_time
[claims@node1 boost_1_53_0]$./bjam

```

##3. Install claims

##4. Run the first query

##5. Appendix