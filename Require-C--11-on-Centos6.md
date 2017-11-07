# Install error requires a C++11 compiler #

Node Version : 8.9.0

```bash
> sha3@1.2.0 install /root/rp-ethrpc/node_modules/sha3
> node-gyp rebuild

make: Entering directory `/root/rp-ethrpc/node_modules/sha3/build'
  CXX(target) Release/obj.target/sha3/src/addon.o
In file included from ../src/addon.cpp:4:
../../nan/nan.h:45:3: error: #error This version of node/NAN/v8 requires a C++11 compiler
In file included from /usr/lib/gcc/x86_64-redhat-linux/4.4.7/../../../../include/c++/4.4.7/memory:83,
                 from /root/.node-gyp/8.9.0/include/node/v8.h:21,
                 from /root/.node-gyp/8.9.0/include/node/node.h:63,
                 from ../src/addon.cpp:1:
```

Install : https://edwards.sdsu.edu/research/c11-on-centos-6/

```bash
wget http://people.centos.org/tru/devtools-2/devtools-2.repo -O /etc/yum.repos.d/devtools-2.repo
yum upgrade
yum install devtoolset-2-gcc devtoolset-2-binutils devtoolset-2-gcc-c++
scl enable devtoolset-2 bash

gcc --version
gcc (GCC) 4.8.2 20140120 (Red Hat 4.8.2-15)
Copyright (C) 2013 Free Software Foundation, Inc.
This is free software; see the source for copying conditions. There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
```


