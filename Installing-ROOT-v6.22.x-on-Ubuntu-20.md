Here are some instructions for building ROOT (v6.22.06) from scratch on Ubuntu 20, using gcc 9.3 and c++17.
This recipe may also work on other Unix flavours, provided the relevant system libraries are available. Information from https://newini.wordpress.com/2017/08/08/install-root

### Required packages

    sudo apt-get install dpkg-dev cmake g++ gcc binutils libx11-dev libxpm-dev \
      libxft-dev libxext-dev python openssl

### Optional packages (recommended)

    sudo apt-get install gfortran libpcre3-dev xlibmesa-glu-dev libglew1.5-dev \
      libftgl-dev libmysqlclient-dev libfftw3-dev libcfitsio-dev graphviz-dev \
      libavahi-compat-libdnssd-dev libldap2-dev python-dev libxml2-dev \
      libkrb5-dev libgsl0-dev

### For using ROOT with python 3 (pyROOT)
    sudo apt install python3-dev

### Download source code

    cd /opt
    sudo mkdir ROOT
    sudo wget https://root.cern/download/root_v6.22.06.source.tar.gz
    sudo tar zxf root_v6.22.06.source.tar.gz
    sudo mv root-6.22.06 6.22.06-source

### Build and install

    sudo mkdir 6.22.06-build
    cd 6.22.06-build
    sudo cmake -DCMAKE_INSTALL_PREFIX=/opt/ROOT/6.22.06 -DCMAKE_CXX_STANDARD=17 \
      -DPYTHON_EXECUTABLE=/usr/bin/python3 ../6.22.06-source
    sudo cmake --build . -- -j4
    sudo make install

The `j4` build option specifies the number of CPU cores (in this case 4).

### Run

    source /opt/ROOT/6.22.06/bin/thisroot.csh
    root







