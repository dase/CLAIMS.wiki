# How to Install
0. Requirement

   (1) Compiler Requirement

        GCC >= 4.7 and support c++11

   (2) Operating System Requirement

        CentOS >= 6.5
        RedHat >= 6.5

1. Install third party library packages

    (1) Download [third party library packages](http://dase.ecnu.edu.cn/claims/download/Thirdparty.tar.gz), and put it in you home folder;

    (2) uncompression the Thirdparty.tar.gz and read the README of the folder

         tar -xzvf Thirdparty.tar.gz 

    (3) run the shell 
      
        cd Thirdparty

        ./Thirdparty.sh

2. Initialize git and git clone CLAIMS

3. Compilation and Installation

    ./build.sh init

    mkdir build

    cd build

    ../configure --prefix=/.../CLAIMS/build/

    make -j4

    make install

4. Configure

    Default configure file at /CLAIMS/conf/config, **please set the path for data and catalog!**

5. Run and Test
    
    cd /.../CLAIMS/build/bin/
    
    ./claimsserver
    
    ./client 127.0.0.1 10000
    
    Note: ./claimsserver -h can give you help, ./client ip port, ./test --ip 127.0.0.1 --port 10000 for test if you have tpc-h partition=1 and sf=1 data 

6. Uninstallation and Clean

    make distclean (at /.../CLAIMS/build/)

    ./build.sh clean (at /.../CLAIMS/)

7. Question



