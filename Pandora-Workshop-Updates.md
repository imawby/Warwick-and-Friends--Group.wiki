In recent years the Pandora workshop has become quite outdated and so here I will try to catalogue mistakes and give suggestions for corrections. Please add any other mistakes you find and feel free to correct any mistakes I have made!

The original workshop demonstrated the use of the Pandora in the MicroBooNE experiment however, the Pandora pattern recognition software itself is detector independent so long as the detector uses LArTPC technology (although a linear collider version does exist...). Therefore, MicroBooNE specifics are only seen in the LArSoft exercises (exercises 1 and possibly 6). 

New students will likely be working on DUNE and so I think it is useful to provide a DUNE specific version of the workshop. In the following I will demonstrate how to create events in the DUNE FD that can be used in the workshop and i'll provide DUNE versions of the LArSoft exercises.

# Creating Events in the DUNE FD

LArSoft is the software used by LArTPC experiments to generate MC events, reconstruct these events and perform analysis on the reconstruction output. To create MC events we begin by setting up LArSoft for DUNE

```
source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh                                                                                            
setup dunetpc v08_43_00 -q e19:prof                                                                                                                           
```

LArSoft uses FHiCL (pronounced fickle) files and those that are used in the event generation to reconstruction stages can be found in the`$DUNETPC_DIR/job/` directory. You can browse these by typing `ls $DUNETPC_DIR/job/` once dunetpc has been setup.

Event creation is comprised of four stages:
### 1. Creation of the initial MC particles

Here you create the event and the initial MC particles. There are many FHiCL files you can use to do this, one example is `$DUNETPC_DIR/job/prod_muminus_0.1-5.0GeV_isotropic_dune10kt_1x2x6.fcl`. After copying such a file to your local area you can now edit the file and set the initial conditions of the event. 






# Pandora Exercise 1: Input From LArSoft



Sorry, I can't test this properly since I can't get the event display through ssh on my mac. But, hopefully this should work.  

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