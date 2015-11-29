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

    (3) yum the shell 
      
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

4. Uninstallation and Clean

    make distclean (at /.../CLAIMS/build/)

    ./build.sh clean (at /.../CLAIMS/)

5. Question



