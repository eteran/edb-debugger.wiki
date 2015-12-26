If you would like to install system wide instead of running from the build directory, please read [[Installing]]

For Fedora 21
================

    # install Capstone 3.0.4
    git clone --depth=50 --branch=3.0.4 https://github.com/aquynh/capstone.git
    pushd capstone
    ./make.sh
    sudo ./make.sh install
    popd

    # build and run edb
    sudo yum install qt-devel
    sudo yum install qt-config
    sudo yum install gcc
    sudo yum install gcc-c++
    sudo yum install boost-devel

    mkdir build
    cd build
    cmake -DCMAKE_INSTALL_PREFIX=/usr/local/ ..
    make
    ./edb

