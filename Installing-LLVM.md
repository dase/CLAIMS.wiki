You have typically two steps to install LLVM on your machine.

#### 1. Update your gcc
This step is a must, as llvm installation requires gcc 4.7 or later version.
To update gcc, you should:
```
$wget http://ftp.gnu.org/gnu/gcc/gcc-4.8.1/gcc-4.8.1.tar.gz
$tar xvf gcc-4.8.1.tar.gz
$cd gcc-4.8.1
$mkdir build
$cd build
$../contrib/download_prerequisites
$../configure --enable-languages=c,c++ --disable-multilib
$make -j4
$sudo make install
$sudo /usr/sbin/update-alternatives --install  /usr/bin/gcc gcc /usr/local/bin/x86_64-unknown-linux-gnu-gcc-4.8.1 40
$sudo /usr/sbin/update-alternatives --install /usr/bin/g++ g++ /usr/local/bin/g++ 40
$sudo cp /usr/local/lib64/libstdc++.so.6.0.18 /usr/lib64/
$sudo ln -sf /usr/lib64/libstdc++.so.6.0.18 /usr/lib64/libstdc++.so.6
$sudo ldconfig
```
An alternative way to install gcc under version of 4.7.1 is to use devtoolsets.
```
$ sudo wget http://people.centos.org/tru/devtools-1.1/devtools-1.1.repo -P /etc/yum.repos.d
$ sudo sh -c 'echo "enabled=1" >> /etc/yum.repos.d/devtools-1.1.repo'
$ sudo yum install devtoolset-1.1 
$ scl enable devtoolset-1.1 bash
```


You may also need to update your gdb to version 7.6.
download  http://ftp.gnu.org/gnu/gdb/
following standard steps: download -> decompress -> ./configure--> make --> sudo make install

#### 2. Install llvm
```
$svn co http://llvm.org/svn/llvm-project/llvm/trunk llvm
$cd llvm/tools
$svn co http://llvm.org/svn/llvm-project/cfe/trunk clang
$cd ..
$cd projects
$svn co http://llvm.org/svn/llvm-project/compiler-rt/trunk compiler-rt
$cd ..
$make build
$cd build
$../configure
$make -j4
$sudo make install
```