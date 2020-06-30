In recent years the Pandora workshop has become quite outdated and so here I will try to catalogue the outdated sections and give suggestions for corrections. Please add any other mistakes you find and feel free to correct any mistakes that I have made!

The original workshop demonstrated the use of the Pandora in the MicroBooNE experiment however, the Pandora pattern recognition software itself is detector independent so long as the detector uses LArTPC technology (although a linear collider version does exist...). Therefore, MicroBooNE specifics are only seen in the LArSoft exercises (exercises 1 and possibly 6) and in xml files. 

New students will likely be working on DUNE and so I think it is useful to provide a DUNE specific version of the workshop. In the following I will demonstrate how to create events in the DUNE FD that can be used in the workshop and i'll provide DUNE versions of the LArSoft exercises.

# Creating Events in the DUNE FD

LArSoft is the software used by LArTPC experiments to generate MC events, reconstruct these events and perform analysis on the reconstruction output. To create MC events we begin by setting up LArSoft for DUNE

```
source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh                                                                                            
setup dunetpc v08_43_00 -q e19:prof                                                                                                                           
```

LArSoft uses FHiCL (pronounced fickle) files and those that are used in the event generation to reconstruction stages can be found in the`$DUNETPC_DIR/job/` directory. Once dunetpc has been setup, you can browse these files by typing `ls $DUNETPC_DIR/job/`.

Event creation is comprised of four stages...

### 1. Creation of the initial MC particles

Here you create the event and the initial MC particles. There are many FHiCL files you can use to do this, one example is `$DUNETPC_DIR/job/prod_muminus_0.1-5.0GeV_isotropic_dune10kt_1x2x6.fcl` which is detailed below. 

```
#include "prodsingle_common_dunefd.fcl"                                                                                                                       
                                                                                                                                                              
process_name: SinglesGen                                                                                                                                      
                                                                                                                                                              
outputs.out1.fileName: "prod_muminus_0.1-5.0GeV_isotropic_dune10kt_1x2x6_gen.root"                                                                            
                                                                                                                                                              
services.Geometry: @local::dune10kt_1x2x6_geo                                                                                                                 
source.firstRun: 20000014                                                                                                                                     
                                                                                                                                                              
physics.producers.generator.PDG: [ 13 ]            # MC particle PDG code                                                                                     
physics.producers.generator.PosDist: 0             # Vertex distribution (Uniform 0, Gaussian 1)                                                              
physics.producers.generator.X0: [ 0 ]              # Mean vertex X coordinate [cm]                                                                            
physics.producers.generator.Y0: [ 0.0 ]            # Mean vertex Y coordinate [cm]                                                                            
physics.producers.generator.Z0: [ 695 ]            # Mean vertex Z coordinate [cm]                                                                            
physics.producers.generator.T0: [ 500.0 ]          # Time offset                                                                                              
physics.producers.generator.SigmaX: [ 360 ]        # X standard deviation [cm]                                                                                
physics.producers.generator.SigmaY: [ 600 ]        # Y standard deviation [cm]                                                                                
physics.producers.generator.SigmaZ: [ 695 ]        # Z standard deviation [cm]                                                                                
physics.producers.generator.SigmaT: [ 500.0 ]      # Time offset standard deviation                                                                           
physics.producers.generator.PDist: 0               # Momentum distribution (Uniform 0, Gaussian 1)                                                            
physics.producers.generator.P0: [ 2.55 ]           # Mean momentum [GeV]                                                                                      
physics.producers.generator.SigmaP: [ 2.45 ]       # Momentum standard deviation                                                                              
physics.producers.generator.AngleDist: 0           # Angular distribution (Uniform 0, Gaussian 1)                                                             
physics.producers.generator.Theta0XZ: [ 0. ]       # Angle from the Z axis to the vector projection in the X-Z plane [degrees]                                
physics.producers.generator.Theta0YZ: [ 0. ]       # Angle from the X-Z plane to the momentum vector [degrees]                                                
physics.producers.generator.SigmaThetaXZ: [ 180. ] # Theta0XZ standard deviation [degrees]                                                                    
physics.producers.generator.SigmaThetaYZ: [ 90. ]  # Theta0YZ standard deviation [degrees]  
```

After copying such a file to your local area you can now modify the file and set the initial conditions of the event you wish to create. To create an event with multiple particles you just have to add another number to the list i.e. `physics.producers.generator.SigmaY: [ 600, 400 ]` and I think you also have to add the line `physics.producers.generator.PadOutVectors: true`.

So that your computer sees this FHiCL file before the original, run the command `export FHICL_FILE_PATH=\path\to\your\directory:$FHICL_FILE_PATH` and to create your events run the command `lar -c prod_muminus_0.1-5.0GeV_isotropic_dune10kt_1x2x6.fcl -n <number of events you wish to create>`. 

Hopefully, you should now have created a file called `prod_muminus_0.1-5.0GeV_isotropic_dune10kt_1x2x6_gen.root`

### 2. Propagation of the particles through the detector volume

Geant4 is used to propagate the created MC particles through the matter of the detector volume. Energy deposition at each step of the propagation and the produced ionisation electrons are determined. The ionisation electrons are then transported to the readout plane and their charge and time information is stored. Alongside this, the production of child particles is simulated and their information is stored.

To run this stage, run the command `lar -c standard_g4_dune10kt_1x2x6.fcl prod_muminus_0.1-5.0GeV_isotropic_dune10kt_1x2x6_gen.root -n <number of events created>`.

You should now have created a file called `prod_muminus_0.1-5.0GeV_isotropic_dune10kt_1x2x6_gen_g4.root`.

### 3. Detector response simulation

In this stage the detector response is simulated. 

To perform this stage, run the command `lar -c standard_detsim_dune10kt_1x2x6.fcl prod_muminus_0.1-5.0GeV_isotropic_dune10kt_1x2x6_gen_g4.root -n <number of events created>`. You should now have a file called `prod_muminus_0.1-5.0GeV_isotropic_dune10kt_1x2x6_gen_g4_detsim.root`.

### 4. The reconstruction

In this stage LArSoft runs Pandora to reconstruct the input hits and output the reconstructed particle flow objects(pfos). The pfos are then used in analysis. In this stage, we can modify the reconstruction FHiCL file so that we can produce .pndr files to use in standalone Pandora. To do this, copy over the `standard_reco_dune10kt.fcl` file to your area and add the line `pandoraWriter: @local::dune_pandorawriter` to producers block and `pandoraWriter` into the reco block (add this after the other pandora named modules). 

To perform this stage, run the command `lar -c standard_reco_dune10kt_1x2x6.fcl prod_muminus_0.1-5.0GeV_isotropic_dune10kt_1x2x6_gen_g4_detsim.root -n <number of events created>`

You should now have a file called `prod_muminus_0.1-5.0GeV_isotropic_dune10kt_1x2x6_gen_g4_detsim_reco.root` and an event file called `Pandora_Events.pndr`. The `Pandora_Events.pndr` is the input event file required for Pandora. 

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