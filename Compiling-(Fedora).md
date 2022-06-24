If you would like to install system wide instead of running from the build directory, please read [[Installing]]

For Fedora 35
================

    # install dependencies
    sudo dnf install git make gcc gcc-c++ boost-devel cmake capstone-devel qt5-qtbase-devel qt5-qtsvg qt5-qtsvg-devel qt5-qtxmlpatterns qt5-qtxmlpatterns-devel graphviz-devel

    # ensure PKG_CONFIG_PATH is set
    export PKG_CONFIG_PATH=/usr/lib64/pkgconfig

    # build and run edb
    git clone --recursive https://github.com/eteran/edb-debugger.git
    cd edb-debugger
    mkdir build
    cd build
    cmake ..
    make
    ./edb

For Fedora 33
================

    # install dependencies
    sudo dnf install git make gcc gcc-c++ boost-devel cmake capstone-devel qt5-qtbase-devel qt5-qtsvg qt5-qtsvg-devel qt5-qtxmlpatterns qt5-qtxmlpatterns-devel

    # build and run edb
    git clone --recursive https://github.com/eteran/edb-debugger.git
    cd edb-debugger
    mkdir build
    cd build
    cmake ..
    make
    ./edb

For Fedora 28
================

    # install dependencies
    sudo dnf install git make qt5-devel gcc gcc-c++ boost-devel cmake capstone-devel

    # build and run edb
    git clone --recursive https://github.com/eteran/edb-debugger.git
    cd edb-debugger
    mkdir build
    cd build
    cmake ..
    make
    ./edb

For Fedora 26
================

    # install dependencies
    sudo dnf install qt5-devel gcc gcc-c++ boost-devel cmake capstone-devel

    # build and run edb
    git clone --recursive https://github.com/eteran/edb-debugger.git
    cd edb-debugger
    mkdir build
    cd build
    cmake ..
    make
    ./edb

For Fedora 23
================

    # install dependencies
    sudo dnf install make automake qt5-qtbase-devel qt5-qtxmlpatterns-devel qt5-qtsvg-devel gcc gcc-c++ boost-devel cmake capstone-devel

    # build and run edb
    git clone --recursive https://github.com/eteran/edb-debugger.git
    cd edb-debugger
    mkdir build
    cd build
    cmake ..
    make
    ./edb

For Fedora 21
================

    # install dependencies
    sudo yum install make automake qt5-qtbase-devel qt5-qtxmlpatterns-devel qt5-qtsvg-devel gcc gcc-c++ boost-devel cmake capstone-devel

    # install Capstone 3.0.4
    git clone --depth=50 --branch=3.0.4 https://github.com/aquynh/capstone.git
    pushd capstone
    ./make.sh
    sudo ./make.sh install
    popd

    # build and run edb
    git clone --recursive https://github.com/eteran/edb-debugger.git
    cd edb-debugger
    mkdir build
    cd build
    cmake ..
    make
    ./edb