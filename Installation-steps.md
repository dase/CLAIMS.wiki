# Installation steps
0. Requirement

   (1) Compiler Requirement

        GCC >= 4.8 
        clang >= 3.2
        support c++11

   (2) Operating System Requirement

        CentOS >= 6.5
        RedHat >= 6.5

1. Install third party library packages

    (1) Download [third party library packages](https://pan.baidu.com/s/1dERdPN7), and put it in your home folder;

    (2) uncompression the thirdparty_lib.tar.gz and read the README of the folder
 ```
     tar -xzvf thirdparty_lib.tar.gz 
 ```
    (3) run the shell  
        Attention: Install process will ask you to write claims_home. (claims_home means the absolute path of CLAIMS folder)
 ```
    cd thirdparty_lib
    
    (autotool folder provide all needed packages for centos7 to build claims )
    
    cd autotools

    ./autotools.sh

    cd ../thirdparty

    ./install.sh
    enter 1
 ```
2. Initialize git and git clone CLAIMS( checkout to latest version)
 ```
     git init

     git clone git@github.com:dase/CLAIMS.git

     git checkout for_auto_test 

 ```
    Maybe you need to add claims_home in ~/.bashrc file. if you forget enter claims_home in (3) step.
 ``` 
    vi ~/.bashrc

    add "export CLAIMS_HOME=/usr/claims/Desktop/git/CLAIMS"
       
    source ~/.bashrc
 ```
3. Compilation and Installation
 ```
    ./build.sh init

    mkdir build

    cd build

    ../configure --prefix=/.../CLAIMS/build/  (The absolute path of build folder)

    make -j4

    make install
 ```
4. Configure

    Default configure file at /CLAIMS/conf/config, **please set the path for data and catalog! and do not forget change ip。** please see [[Configure]].
    
     **In standalone mode**
    you just need set data directory.
    
         eg. data="/home/claims/Desktop/data/"  

    **Do not forget the slash at the end of it.** 
     
         data="/home/claims/Desktop/data" is wrong example
                                      
5. Run and Test
 ```   
    cd /.../CLAIMS/build/bin/
    
    ./claimsserver -c ../../conf/config
    
    ./client 127.0.0.1 10000
 ``` 
  
    Note: ./claimsserver -h can give you help, ./client ip port


    ./test --ip 127.0.0.1 --port 10000 for test if you have tpc-h sf=1 data 
    and load it with partition=1. please see [[DDL of SQL]].

6. Uninstallation and Clean
 ```
    make distclean (at /.../CLAIMS/build/)

    ./build.sh clean (at /.../CLAIMS/)
 ```
7. FAQ:

    (1) 链接是出现undefined reference to `boost::archive::archive_exception::archive_exception()'./demo.o: In  function `void boost::archive 类似错误。
    该错误表现为缺少动态链接库。但可能是由于未include正确的boost头文件导致的。在编译的include设置中添加如下路径：/home/imdb/supports/boost_1_53_0
    

   （2）遇到 'gets' undeclared here (not in a function)问题
       使用 find -name stdio.h  然后将 stdio.h 中
    ``` 
     _GL_WARN_ON_USE (gets, "gets is a security hole - use fgets instead");
    ``` 
    改为
    ```      
     #if defined(__GLIBC__) && !defined(__UCLIBC__) && !__GLIBC_PREREQ(2, 16)
     _GL_WARN_ON_USE (gets, "gets is a security hole - use fgets instead");
     #endif
    ``` 
    (3) Error: JAVA_HOME is not set.

        1).修改/Hadoop/conf/hadoop-env.sh

        2).添加export JAVA_HOME="/home/.../thirdparty/jdk1.7.0_71"(根据本地路径的不同而设置)