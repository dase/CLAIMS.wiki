# Installation steps
0. Requirement

   (1) Compiler Requirement

        GCC >= 4.7 and support c++11

   (2) Operating System Requirement

        CentOS >= 6.5
        RedHat >= 6.5

1. Install third party library packages

    (1) Download [third party library packages](http://dase.ecnu.edu.cn/claims/download/Thirdparty.tar.gz), and put it in you home folder;

    (2) uncompression the Thirdparty.tar.gz and read the README of the folder
 ```
         tar -xzvf Thirdparty.tar.gz 
 ```
    (3) run the shell 
 ```    
        cd Thirdparty

        ./Thirdparty.sh
 ```
2. Initialize git and git clone CLAIMS

3. Compilation and Installation
 ```
    ./build.sh init

    mkdir build

    cd build

    ../configure --prefix=/.../CLAIMS/build/

    make -j4

    make install
 ```
4. Configure

    Default configure file at /CLAIMS/conf/config, **please set the path for data and catalog!**

5. Run and Test
    ```   
    cd /.../CLAIMS/build/bin/
    
    ./claimsserver
    
    ./client 127.0.0.1 10000
    ``` 
  
    Note: ./claimsserver -h can give you help, ./client ip port, ./test --ip 127.0.0.1 --port 10000 for test if you have tpc-h partition=1 and sf=1 data 

6. Uninstallation and Clean
  ```
    make distclean (at /.../CLAIMS/build/)

    ./build.sh clean (at /.../CLAIMS/)
 ```
7. FAQ:

    (1) 程序运行时提示: error while loading shared libraries: libboost_serialization.so.1.53.0: cannot open shared object file: No such file or directory. 出现这一问题的原因是运行程序的机器没有制定包含有libboost_serialization.so.1.53.0.so的路径。解决方案，创建文件imdb.conf,输入相应的路径。

    sudo vi etc/ld.so.conf.d/imdb.conf 在文件里插入路径 /home/imdb/supports/boost_1_53_0/stage/lib

    sudo ldconfig

    (2) 程序运行时提示：deeor while loading shared libraries: libjvm.so: cannot open shared object file: No such file or directory. 这个问题解决方案与1相同，加入libjvm.so的路径即可

    (3) 程序运行是提示：error while loading shared libraries: libxs.so.2: cannot open shared object file: No such file or directory 和上一个问题一样，首先保证xs正确安装，其次在imdb.confg中添加路径/usr/local/lib。

    (4) 运行时 Theron报错 "Check network is enable...."

    出现这一问题的主要原因是：Theron没法通过制定的ip和port连接目标endpoint。如果是在集群上运行出现这一错误，要主看查看自己程序运行时的配置文件路径中的端口段是否与别人重复。此外，还需要排除自己没有未关闭的Claims程序（未关闭的话，会占用端口）。防火墙未关闭也是一个潜在的原因。 本地调试运行是，要修改两个配置文件中的ip地址为本机的ip。

    (5) 链接是出现undefined reference to `boost::archive::archive_exception::archive_exception()'./demo.o: In  function `void boost::archive 类似错误。
    该错误表现为缺少动态链接库。但可能是由于未include正确的boost头文件导致的。在编译的include设置中添加如下路径：/home/imdb/supports/boost_1_53_0