claims开发环境配置

github账号申请和eclipse github插件配置（自己解决）：

让你的机器连外网和连集群，我们集群的网段是10.11.1.*。你插上网线所在的网段是学校内网，所以你通过学校登录学校帐号能够连接外网，然后你必须通过VPN连接内网，找集群管理员张晨东首先让他给你分配一个VPN帐号，然后参考：https://github.com/wangli1426/Claims/wiki/%E9%9B%86%E7%BE%A4vpn%E8%AE%BE%E7%BD%AE 

Claims开发环境配置：

claims是master-slaves架构的分布式内存OLAP分析系统，对于claims开发环境，与其底层采用的文件系统HDFS、线程并发库theron、socket库libxs、配置文件解析库libconfig++和序列化库boost_serialization库都存在依赖关系。

由于集群环境下其他组要使用hadoop的影响，hadoop安装在NewHadoop用户下，claims的测试也是基于NewHadoop的hdfs。所以在本机上开发，为了与集群环境保持一致，新建用户NewHadoop：

[root@casa~]$useradd NewHadoop

[root@casa~]$passwd NewHadoop

现在我们用到的所有的第三方包我都放在了imdb@10.11.1.199:/home/imdb/repo中，imdb@10.11.1.199:/home/imdb/repo中的东西拷贝到你的机器上，然后在NewHadoop用户下新建java和hadoop目录

[root@casa~]$su NewHadoop

[NewHadoop@casa~]$mkdir java

[NewHadoop@casa~]$mkdir hadoop

[NewHadoop@casa~]$ssh imdb@10.11.1.199

[imdb@s99 repo]$ scp hadoop-1.0.3.tar.gz NewHadoop@10.11.1.174:/home/NewHadoop/hadoop/

[imdb@s99 repo]$ scp jdk-7u45-linux-x64.tar.gz NewHadoop@10.11.1.174:/home/NewHadoop/java/

配置hdfs和java1.7，也就是解压就行。命令如下：

[NewHadoop@casa~]$cd /home/NewHadoop/java

[NewHadoop@casa~]$tar zxvf jdk-7u45-linux-x64.tar.gz

[NewHadoop@casa~]$tar zxvf hadoop-1.0.3.tar.gz

 

由于我们系统的调试用户为imdb。所以你还应该建立imdb的用户，然后将系统索要依赖的第三方包拷贝和安装在imdb用户相应的目录中。

[root@casa~]$useradd imdb

[root@casa~]$passwd imdb

[root@casa~]$su imdb

建立读配置文件目录：

[imdb@casa~]$mkdir config

建立包存放目录：

[imdb@casa~]$mkdir tools

建立第三方包支持的安装目录：

[imdb@casa~]$mkdir supports

回到imdb@10.11.1.199:/home/imdb/repo中，然后依次将包拷到你的机器上安装

[imdb@s99 repo]$ scp boost_1_53_0.tar.gz NewHadoop@10.11.1.174:/home/imdb/tools

[imdb@s99 repo]$ scp libxs-1.2.0.tar.gz NewHadoop@10.11.1.174:/home/imdb/tools

[imdb@s99 repo]$ scp libconfig-1.4.9.tar NewHadoop@10.11.1.174:/home/imdb/tools

[imdb@s99 repo]$ scp Theron-5.01.01.zip NewHadoop@10.11.1.174:/home/imdb/tools

下面我们回到你的本机imdb@casa，依次安装各个第三方包并且配置各自的环境。

安装numa，因为你已经联网，执行numa包的下载安装命令：

[root@casa~]$yum install numactl-devel

[root@casa ~]$yum install numactl

安装libxs包，make安装，命令如下：

 [imdb@casa tools]$cp libxs-1.2.0.tar.gz ../supports/

 [imdb@casa tools]$cd ../supports

 [imdb@casa supports]$tar zxvf libxs-1.2.0.tar.gz

[imdb@casa supports]$cd libxs-1.2.0

[imdb@casa supports]$./configure

[imdb@casa libxs-1.2.0]$make check

[imdb@casa libxs-1.2.0]$su

[root@casa libxs-1.2.0]$make install

[root@casa libxs-1.2.0]$ldconfig

安装Theron包，make安装，命令如下：

[imdb@casa tools]$cp Theron-5.01.01.zip ../supports/

[imdb@casa tools]$cd ../supports/ 

[imdb@casa supports]$cd Theron-5.01.01

[imdb@casa Theron-5.01.01]$./configure

[imdb@casa Theron-5.01.01]$make

安装libconfig包，make安装，命令如下：

[imdb@casa tools]$cp libconfig-1.4.9.tar ../supports/

[imdb@casa tools]$cd ../supports/

[imdb@casa supports]$cd libconfig-1.4.9

[imdb@casa libconfig-1.4.9]$./configure

[imdb@casa libconfig-1.4.9]$make

[imdb@casa libconfig-1.4.9]$make install

安装boost序列化库，暂时我们只是利用了boost的序列化库：

 [imdb@casa tools]$cp boost_1_53_0.tar.gz ../supports/ 

 [imdb@casa tools]$cd ../supports/

 [imdb@casa supports]$cd boost_1_53_0

[imdb@casa boost_1_53_0]$./bootstrap.sh --with-libraries=serialization

[imdb@casa boost_1_53_0]$./bjam

eclipse中配置环境以及编译代码：

打开eclipse，从github将https://github.com/wangli1426/Claims 拉取项目，右击属性-》C/C++构建-》设置-》gcc-c++ compiler-》包含-》

将theron和hdfs的include文件的路径加进去，如图：

点击gcc-c++ linker-》库，如图：

点击gcc-c++ linker-》杂项，如图：

如果编译成功，你将可以得到编译产生的可执行二进制文件，如果你要提交代码运行项目，首先要配置cssh，然后你可以分布式调试代码，或者运行系统。

配置cssh请google“安装配置cssh”

**FQA:**

1.程序运行时提示: error while loading shared libraries: libboost_serialization.so.1.53.0: cannot open shared object file: No such file or directory.
出现这一问题的原因是运行程序的机器没有制定包含有libboost_serialization.so.1.53.0.so的路径。解决方案，创建文件imdb.conf,输入相应的路径。

>> sudo vi etc/ld.so.conf.d/imdb.conf
在文件里插入路径 /home/supports/boost_1_53_0/stage/lib

>> sudo ldconfig

2.程序运行时提示：deeor while loading shared libraries: libjvm.so: cannot open shared object file: No such file or directory.
这个问题解决方案与1相同，加入libjvm.so的路径即可

3. 运行时 Theron报错 "Check network is enable...."
出现这一问题的主要原因是：Theron没法通过制定的ip和port连接目标endpoint。如果是在集群上运行出现这一错误，要主看查看自己程序运行时的配置文件路径中的端口段是否与别人重复。此外，还需要排除自己没有未关闭的Claims程序（未关闭的话，会占用端口）。防火墙未关闭也是一个潜在的原因。

