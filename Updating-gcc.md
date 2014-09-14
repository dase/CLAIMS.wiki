c++11 and llvm require gcc version later than 4.7.


Updating gcc directly usually causes nightmare. 

An alternative way to install gcc under version of 4.7.1 is to use devtoolsets 1.1. By using devtoolsets, you can freely switch the gcc version between 4.7 and the original version.


```
$ sudo wget http://people.centos.org/tru/devtools-1.1/devtools-1.1.repo -P /etc/yum.repos.d
$ sudo sh -c 'echo "enabled=1" >> /etc/yum.repos.d/devtools-1.1.repo'
$ sudo yum install devtoolset-1.1 
```
You can change the gcc version for a terminal by running the following command.
```
$ scl enable devtoolset-1.1 bash
```
If you want to switch back to the original version, just open a new terminal.

The command for checking gcc version is 
``` $ gcc -v ```