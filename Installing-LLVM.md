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
$make -j8
$sudo make install
$/usr/sbin/update-alternatives --install  /usr/bin/gcc gcc /usr/local/bin/x86_64-unknown-linux-gnu-gcc-4.8.1 40
$/usr/sbin/update-alternatives --install /usr/bin/g++ g++ /usr/local/bin/g++ 40
```

#### 2. Install llvm
```