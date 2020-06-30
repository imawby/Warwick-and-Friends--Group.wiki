The Pandora workshop has become quite outdated and so here I will try to catalogue mistakes and give suggestions for corrections. Please add any other mistakes you find and feel free to correct any mistakes I have made!

# Pandora Exercise 1: LArSoft Inputs


# Pandora Exercise 2: A New Algorithm

## The setup.sh script

First, you need to create a setup.sh script. This script will setup everything you need to run Pandora e.g. ROOT and so you will need to source this everytime you begin a new session, this is done by the command `source setup.sh`. Here is an example, that should contain everything you need

```
source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh 
setup gcc v7_3_0 
setup git v2_15_1 
setup root v6_16_00 -q e17:prof 

export $MY_TEST_AREA=/path/to/your/test/area
```

## Build Standard Pandora + Workshop Pandora

After you have sourced your setup script, we can now install and build Pandora. There are several build options (see https://github.com/PandoraPFA/Documentation) but below is my favourite. For the workshop, in addition to 'Standard Pandora' you will need to clone the workshop Pandora repository. The directory LArMachineLearningData is also required to run Pandora and so we must clone this too.

```
cd $MY_TEST_AREA
git clone https://github.com/PandoraPFA/PandoraPFA.git
cd PandoraPFA

cd $MY_TEST_AREA
git clone https://github.com/PandoraPFA/PandoraSDK.git
cd PandoraSDK
mkdir build
cd build
cmake -DCMAKE_MODULE_PATH=$MY_TEST_AREA/PandoraPFA/cmakemodules  -DCMAKE_CXX_FLAGS=-std=c++17 ..
make -j4 install

cd $MY_TEST_AREA
git clone https://github.com/PandoraPFA/PandoraMonitoring.git
cd PandoraMonitoring
mkdir build
cd build
cmake -DCMAKE_MODULE_PATH="$MY_TEST_AREA/PandoraPFA/cmakemodules;$ROOTSYS/etc/cmake" -DPandoraSDK_DIR=$MY_TEST_AREA/PandoraSDK -DCMAKE_CXX_FLAGS=-std=c++17 ..
make -j4 install

cd $MY_TEST_AREA
wget http://bitbucket.org/eigen/eigen/get/3.3.4.tar.gz
tar -xf 3.3.4.tar.gz
mv eigen-eigen-5a0156e40feb Eigen3
cd Eigen3
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX=$MY_TEST_AREA/Eigen3/ ..
make -j4 install

cd $MY_TEST_AREA
git clone https://github.com/PandoraPFA/LArContent.git
cd LArContent
mkdir build
cd build
cmake -DCMAKE_MODULE_PATH="$MY_TEST_AREA/PandoraPFA/cmakemodules;$ROOTSYS/etc/cmake" -DPANDORA_MONITORING=ON -DPandoraSDK_DIR=$MY_TEST_AREA/PandoraSDK -DPandoraMonitoring_DIR=$MY_TEST_AREA/PandoraMonitoring -DEigen3_DIR=$MY_TEST_AREA/Eigen3/share/eigen3/cmake/ -DCMAKE_CXX_FLAGS=-std=c++17 ..
make -j4 install

cd $MY_TEST_AREA
git clone https://github.com/PandoraPFA/LArReco.git
cd LArReco
mkdir build
cd build
cmake -DCMAKE_MODULE_PATH="$MY_TEST_AREA/PandoraPFA/cmakemodules;$ROOTSYS/etc/cmake" -DPANDORA_MONITORING=ON -DPandoraSDK_DIR=$MY_TEST_AREA/PandoraSDK/ -DPandoraMonitoring_DIR=$MY_TEST_AREA/PandoraMonitoring/ -DLArContent_DIR=$MY_TEST_AREA/LArContent/ -DCMAKE_CXX_FLAGS=-std=c++17 ..
make -j4 install

cd $MY_TEST_AREA 
git clone https://github.com/PandoraPFA/WorkshopContent
cd WorkshopContent
mkdir build
cd build
cmake -DCMAKE_MODULE_PATH="$MY_TEST_AREA/PandoraPFA/cmakemodules;$ROOTSYS/etc/cmake" -DPandoraSDK_DIR=$MY_TEST_AREA/PandoraSDK/  -DPANDORA_MONITORING=ON -DPandoraMonitoring_DIR=$MY_TEST_AREA/PandoraMonitoring/ -DLArContent_DIR=$MY_TEST_AREA/LArContent/ -DCMAKE_CXX_FLAGS=-std=c++17 ..
make -j4 install

cd $MY_TEST_AREA 
git clone https://github.com/PandoraPFA/LArMachineLearningData.git
```

We must now add the line `export FW_SEARCH_PATH=MY_TEST_AREA/LArMachineLearningData:$FW_SEARCH_PATH` to our setup.sh script so that Pandora is able to 'see' the LArMachineLearningData repository. 

## Exercise 2: General Comments

* Slide 22: Make sure you register the algorithm factory exactly where it tells you to!
* Slide 23: You can use `make -j4 install` for a faster build
* Slide 24: Geometry xml files can be found in the directory `$MY_TEST_AREA/LArReco/geometry/`, pick the xml script that is relevant to your events

## Exercise 2: Slide Updates

* Slide 19: The xml script `PandoraSettings_Workshop.xml` is found in the directory `settings/PandoraSettings_Workshop.xml` as opposed to `scripts/PandoraSettings_Workshop.xml` 

# Pandora Exercise 3: A New Algorithm