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

Hopefully, the line `Art has completed and will exit with status 0` was printed to your screen and you should now see a file called `prod_muminus_0.1-5.0GeV_isotropic_dune10kt_1x2x6_gen.root`.

### 2. Propagation of the particles through the detector volume

Geant4 is used to propagate the created MC particles through the matter of the detector volume. 

To run this stage, run the command `lar -c standard_g4_dune10kt_1x2x6.fcl prod_muminus_0.1-5.0GeV_isotropic_dune10kt_1x2x6_gen.root -n <number of events created>`. You should now have created a file called `prod_muminus_0.1-5.0GeV_isotropic_dune10kt_1x2x6_gen_g4.root`.

### 3. Detector response simulation

In this stage the detector response is simulated. 

To perform this stage, run the command `lar -c standard_detsim_dune10kt_1x2x6.fcl prod_muminus_0.1-5.0GeV_isotropic_dune10kt_1x2x6_gen_g4.root -n <number of events created>`. You should now have a file called `prod_muminus_0.1-5.0GeV_isotropic_dune10kt_1x2x6_gen_g4_detsim.root`.

### 4. The reconstruction

In this stage LArSoft runs Pandora to reconstruct the input hits and output the reconstructed particle flow objects(pfos) which are used in analysis. In this stage, we can modify the reconstruction FHiCL file so that we produce .pndr files to use in standalone Pandora. To do this, copy over the `standard_reco_dune10kt.fcl` file to your area and add the line `pandoraWriter: @local::dune_pandorawriter` to producers block and `pandoraWriter` into the reco block (add this after the other pandora named modules). 

To perform this stage, run the command `lar -c standard_reco_dune10kt_1x2x6.fcl prod_muminus_0.1-5.0GeV_isotropic_dune10kt_1x2x6_gen_g4_detsim.root -n <number of events created>`. You should now have a file called `prod_muminus_0.1-5.0GeV_isotropic_dune10kt_1x2x6_gen_g4_detsim_reco.root` and an event file called `Pandora_Events.pndr`. `Pandora_Events.pndr` is the input event file required for Pandora. 

# Pandora Exercise 1: Input From LArSoft

Sorry, I can't test this properly since I can't get the event display through ssh on my mac. But, hopefully this should work...  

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

After you have sourced your setup script, we can now install and build Pandora. There are several build options (see https://github.com/PandoraPFA/Documentation) but below is my favourite. For the workshop, in addition to 'Standard Pandora' you will need to clone the Pandora workshop repository. The directory LArMachineLearningData is also required to run Pandora and so we must clone this too.

```
cd $MY_TEST_AREA
git clone https://github.com/PandoraPFA/PandoraPFA.git
cd PandoraPFA

cd $MY_TEST_AREA
git clone https://github.com/PandoraPFA/PandoraSDK.git
cd PandoraSDK
mkdir build
cd build
cmake -DCMAKE_MODULE_PATH=$MY_TEST_AREA/PandoraPFA/cmakemodules -DCMAKE_CXX_FLAGS=-std=c++17 ..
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

We must now add the line `export FW_SEARCH_PATH=$MY_TEST_AREA/LArMachineLearningData:$FW_SEARCH_PATH` to our setup.sh script so that Pandora is able to 'see' the LArMachineLearningData repository. 

## Exercise 2: General Comments

* Slide 22: Make sure you register the algorithm factory exactly where it tells you to!
* Slide 23: You can use `make -j4 install` for a faster build.
* Slide 24: Geometry xml files can be found in the `$MY_TEST_AREA/LArReco/geometry/` directory, pick the xml script that is relevant to your events (for this workshop use PandoraGeometry_DUNEFD_1x2x6.xml). For interest, this geometry file corresponds to the DUNE FD test volume, a much smaller version of the DUNE FD. 
* Slide 24: Some event files have been created by Mousam and can be found in the `/storage/epp2/phrwdg/Dune/michel/event_samples` directory - pick any file with the .pndr extension.

### Other Event Files

As a group, we usually store the event files that we run our reconstruction on in the area `/storage/dune`. Here is a brief overview of the contents of the directories you'll find in this area and the corresponding geometry files you'll need to use to run them:

* dune10kt_1x2x6_mcc11-0_samples: MC neutrino events in the DUNE FD test volume. This directory includes event files with and without hit width information. The 'nu' directory refers to muon neutrinos. (PandoraGeometry_DUNEFD_1x2x6.xml)
* protodune-sp_mcc12-0_samples: MC cosmic ray muon + testbeam events in the ProtoDUNE detector. In this directory the different energies correspond to the energy of the testbeam. (PandoraGeometry_ProtoDUNE.xml)
* DUNEFD_FullGeometry_SingleCRMuons: MC single high energy CR muon events in the full geometry DUNE FD (I often refer to them as 'viktor's events'). As a heads up, a lot of the events are empty. (PandoraGeometry_DUNEFD.xml)
* protodune_data: Real data cosmic ray muon + testbeam events in the ProtoDUNE detector. (PandoraGeometry_ProtoDUNE.xml)


## Exercise 2: Slide Updates

* Slide 19: The xml script `PandoraSettings_Workshop.xml` is found in the directory `settings/PandoraSettings_Workshop.xml` as opposed to `scripts/PandoraSettings_Workshop.xml` 

# Pandora Exercise 3: A New Algorithm

## Exercise 3: General Comments

* Slide 5: Don't forget to remove the `/*` and `*/` around xmlHandle (these are there initially so the compiler doesn't complain about you not using the xmlHandle variable).
* Slide 6: Once you've made a change to your .cc or .h file you'll have to compile your code. So, head to `$MY_TEST_AREA/build` and type `make -j4 install`. You do not have to recompile if you make a change to the .xml file and if you add a new algorithm you have to rerun the `cmake` command in the `$MY_TEST_AREA/build` directory. 
* Slide 7: Don't forget to include the header file `larpandoracontent/LArHelpers/LArClusterHelper.h` and add the line `using namespace lar_content;`. This will probably be the last time I point out the `#include` changes, so make sure you're including all the headers you need to!!
* I was seeing the error `VisualMonitoringAlgorithm: mc particle list unavailable`. Essentially this means that the LArVisualMonitoring algorithm cannot display the MC particle list because it cannot find a list with that name. The list of MC particles is actually called `Input` so in the xml, in the LArVisualMonitoring block, change `<MCParticleListNames>MCParticleList3D</MCParticleListNames>` to `<MCParticleListNames>Input</MCParticleListNames>`.

## Exercise 3: Slide Updates

* Slide 13: The sorting function `LArMCParticleHelper::SortBySource` no longer exists so we will have to sort the MCParticles another way. We can view our options by opening the file `$MY_TEST_AREA/LArContent/larpandoracontent/LArHelpers/LArMCParticleHelper.h`. It turns out we only have the option `LArMCParticleHelper::SortByMomentum`.
* Slide 17: Change the line `parameters.m_caloHitList.insert(pCaloHit); to `parameters.m_caloHitList.push_back(pCaloHit);`.
* Slide 19 (?): When you run your, now, cluster creation algorithm you're likely to get the error `PandoraContentApi::AddToCluster(*this, pCluster, pCaloHit) return STATUS_CODE_NOT_ALLOWED`. The reason for this is also why you were likely seeing the print statement `CaloHitList contains hits from multiple views` when trying to visualise the calo hits in the previous step. You cannot create a cluster that has hits from different views, clusters are really 2D objects so this has no physical meaning. Th error happens because you are calling the current calo hit list which is likely to be the `CaloHitList2D` list - this contains all 2D hits and so hits from different views. We need to instead call a calo hit list with hits from one view, let's get the W list (it's everyone favourite). To do this, replace the line `PANDORA_RETURN_RESULT_IF(STATUS_CODE_SUCCESS, !=, PandoraContentApi::GetCurrentList(*this, pCaloHitList))` with `PANDORA_RETURN_RESULT_IF(STATUS_CODE_SUCCESS, !=, PandoraContentApi::GetList(*this, "CaloHitListW", pCaloHitList));`.
Slide 24: Okay so now in this slide we have created a more formal block of clustering algorithms. In this stage, we have made our CaloHitList input configurable (this is done in the line `<InputCaloHitListName>CaloHitListW</InputCaloHitListName>`). Although passing in this information is only half the story, we need to catch it in our algorithm. This is done in the ReadSettings function so add the line

```
PANDORA_RETURN_RESULT_IF_AND_IF(STATUS_CODE_SUCCESS, STATUS_CODE_NOT_FOUND, !=, XmlHelper::ReadValue(xmlHandle,
     "InputCaloHitListName", m_inputCaloHitListName));  
```
to the MyTestAlgorithm.cc file. We also need to create the m_inputCaloHitListName member variable and initialise it in the constructor. We can then change the line `PANDORA_RETURN_RESULT_IF(STATUS_CODE_SUCCESS, !=, PandoraContentApi::GetList(*this, "CaloHitListW", pCaloHitList));` to `PANDORA_RETURN_RESULT_IF(STATUS_CODE_SUCCESS, !=, PandoraContentApi::GetList(*this, m_inputCaloHitListName, pCaloHitList));`. So now, we can cluster any CaloHit list we pass in!

# Pandora Exercise 4: 

## Exercise 4: General Comments

* Slide 3: As more info to the statement 'These could be formed by your earlier Clustering test algorithm, or you could choose to use an existing Pandora algorithm'. Clustering algorithms are found in the `$MY_TEST_AREA/LArContent/larpandoracontent/LArTwoDReco/LArClusterCreation/` directory.
* Slide 10: To run this, make sure you have added the constructor and required member variables to your .h file

```
/**
 * @brief Default constructor
 */
MyClusterMergingAlgorithm(); 

std::string m_inputClusterListName;
unsigned int m_minClusterCaloHits;
float m_maxClusterSeparation;
```

and to your .cc file 

```
MyClusterMergingAlgorithm::MyClusterMergingAlgorithm() :
    m_inputClusterListName(),
    m_minClusterCaloHits(5),
    m_maxClusterSeparation(3.f)
{
}

PANDORA_RETURN_RESULT_IF(STATUS_CODE_SUCCESS, !=, XmlHelper::ReadValue(xmlHandle,
    "InputClusterListName", m_inputClusterListName));

PANDORA_RETURN_RESULT_IF_AND_IF(STATUS_CODE_SUCCESS, STATUS_CODE_NOT_FOUND, !=, XmlHelper::ReadValue(xmlHandle,
     "MinClusterCaloHits", m_minClusterCaloHits));
    
PANDORA_RETURN_RESULT_IF_AND_IF(STATUS_CODE_SUCCESS, STATUS_CODE_NOT_FOUND, !=, XmlHelper::ReadValue(xmlHandle,
     "MaxClusterSeparation", m_maxClusterSeparation));
```

* I'll remind you to add `#include "workshopcontent/Algorithms/MyClusterMergingAlgorithm.h" and	``PANDORA_THROW_RESULT_IF(pandora::STATUS_CODE_SUCCESS, !=, PandoraApi::RegisterAlgorithmFactory(*pPandora, "MyClusterMerging", new workshop_content::MyTestAlgorithm::Factory));` to `$MY_TEST_AREA/WorkshopContent/workshopcontent/Test/PandoraWorkshop.cc` because I forgot... If you see the error `Algorithm type 'MyClusterMerging' not registered with pandora algorithm manager.` you've probably forgotten to do this. Also, don't forget to run the cmake command as well as `make -j4 install`!
* Slide 17: If you've used my build you'll find the `LArTwoDSlidingFitResult` header in the `$MY_TEST_AREA/LArContent/larpandoracontent/LArObjects/` direction. Also, m_slidingFitWindow = 20 is usually a good value to use.
* If you get the error `MyClusterMergingAlgorithm::AreClustersAssociated STATUS_CODE_NOT_FOUND` it is probably because the function `LArPointingClusterHelper::GetClosestVertices` cannot find a pair of closest vertices that make sense (for example if one cluster lies within another). This is probably because you've picked really high values of impactL and impactT. You can visualise the clusters and find a suitable value or just happily ignore the error...

## Exercise 4: Slide Updates

* Slide 4: The vector method `count` no longer exists. The relevant code is asking 'is this cluster in this vector'. We can instead use std::find and create a bool such as `const bool isParentDefunct(std::find(defunctClusters.begin(), defunctClusters.end(), pParentCluster) != defunctClusters.end());`. If the cluster is found in the list, then std::find will return an iterator to that element. If not, std::find will return an iterator to the end of the list. So, change the if statement to use the boolean and make the same changes to the latter call to count.
* Slide 4: Again, replace `insert` with `push_back`.
* Slide 4: Again, you'll have to add the `"larpandoracontent/LArHelpers/LArClusterHelper.h"` header file and the `lar_content` namespace.
* Slide 12: Add m_maxImpactL and m_maxImpactT to .h, ReadSettings, the constructor and the .xml.
* Slide 13: Change insert to push_back
* Slide 18: The LArEventValidation algorithm has since been upgrade to two separate algorithms: the LArNeutrinoEventValidation algorithm and LArTestBeamEventValidation algorithm. You have to answer the question 'What is my event?'. If the answer is 'A neutrino event' then just put this in your .xml file

```
    <algorithm type = "LArNeutrinoEventValidation">
        <CaloHitListName>CaloHitListW</CaloHitListName>
        <MCParticleListName>Input</MCParticleListName>
        <PfoListName>MyFirstParticlesW</PfoListName>
        <UseTrueNeutrinosOnly>false</UseTrueNeutrinosOnly>
        <PrintAllToScreen>true</PrintAllToScreen>
        <PrintMatchingToScreen>true</PrintMatchingToScreen>
        <MinPrimaryGoodViews>1</MinPrimaryGoodViews>
        <WriteToTree>false</WriteToTree>
        <OutputTree>Validation</OutputTree>
        <OutputFile>Validation.root</OutputFile>
    </algorithm>
```

If you are using a ProtoDUNE testbeam event OR an event that you have created, then simply put this in your .xml file

```
    <algorithm type = "LArTestBeamEventValidation">
        <CaloHitListName>CaloHitListW</CaloHitListName>
        <MCParticleListName>Input</MCParticleListName>
        <PfoListName>MyFirstParticlesW</PfoListName>
        <PrintAllToScreen>true</PrintAllToScreen>
        <PrintMatchingToScreen>true</PrintMatchingToScreen>
        <WriteToTree>false</WriteToTree>
        <OutputTree>Validation</OutputTree>
        <OutputFile>Validation.root</OutputFile>
        <MinPrimaryGoodViews>1</MinPrimaryGoodViews>
    </algorithm>    
```

# Pandora Exercise 5: 

## Exercise 5: General Comments
* Slide 4: `larpandoracontent/LArUtility/NeutrinoParentAlgorithm.cc` no longer exists, neither does the examples in ` $MY_TEST_AREA/WorkshopContent/scripts/uboone/`. I think that in 'real Pandora' we always choose strategy 1, that is we cluster the U, V and W hits in isolation and repeat the same cluster block three times with a different input CaloHit list each time.
* Slide 6: You'll likely see the error `VisualMonitoringAlgorithm: pfo list MyParticles unavailable.` and, if you've kept the EventValidation algorithm in, you'll get an exception thrown. This is just because we haven't actually created any pfos and so the list MyParticles doesn't actually exist yet...
* Slide 9: You'll need to include the LArClusterHelper header by `#include "larpandoracontent/LArHelpers/LArClusterHelper.h"` and the lar_content namespace by `using namespace lar_content`
* Slide 11: You'll need to include the LArGeometryHelper header and LArTwoDSlidingFitResult header by `#include "larpandoracontent/LArHelpers/LArGeometryHelper.h"` and `#include "#include "larpandoracontent/LArObjects/LArTwoDSlidingFitResult.h"`. 
* Slide 11: Also, you'll need to create the m_slidingFitWindow member variable and initialise it in your constructor (also add it to the ReadSettings function so it we can easily reset it in the xml). m_slidingFitWindow is an integer, a good value to use is about 20.
* Slide 12: Replace `insert` with `push_back`
* Slide 12: At this stage, it is possible to compile your code and it will run. However, it won't actually create any pfos and you'll see `VisualMonitoringAlgorithm: pfo list MyParticles unavailable` printed to your screen. This is because the function `MyParticleCreationAlgorithm::GetOverlapFigureOfMerit` always returns 0.f as the figure of merit because there isn't any logic in place to determine this number (but, if you change this to 1.f you should see some pfos). Here, the figure of merit is essentially how well your clusters match - you'll add some logic to determine this in the next steps.
* Slide 13: Add this code directly after the line `// TODO - Make decisions`.
* Slide 13: Again change `insert` to `push_back`
* Slide 13: I cannot stress how important and useful the PandoraMonitoringApi functions are so please spend some time here and check out the functions in `$MY_TEST_AREA/PandoraMonitoring/include/PandoraMonitoring.h` so see what other objects you can visualise. 
* Slide 15: This code replaces that which you just added under the line `// TODO - Make decisions`.
* Slide 15: Some more calls to `insert` to replace
* Slide 18: See the above notes about the LArEventValidation algorithm, although hopefully you've left you code in the .xml file. We will have to change it.. First, remove the line `<MinPrimaryGoodViews>2</MinPrimaryGoodViews>` (we only had that in previously because we had created a pfo with hits in a single view). As we have now clustered the hits in all views we can now examine all 2D hits, so change `<CaloHitListName>CaloHitListW</CaloHitListName>` to `<CaloHitListName>CaloHitList2D</CaloHitListName>` and update the pfo list we are examining to `<PfoListName>MyParticles</PfoListName>`.

# Pandora Exercise 7: 

## Exercise 7: Slide Updates

* Slide 4: The .xml file `PandoraSettings_MicroBooNE_SingleNeutrino.xml`. But we can get a similar one, copy over the file `$MY_TEST_AREA/LArReco/settings/PandoraSettings_Neutrino_DUNEFD.xml` into your `$MY_TEST_AREA/WorkshopContent/settings/` directory (i'm assuming that your events are in the DUNE FD. If this isn't true, pick the relevant .xml for your detector that contained the word `Neutrino` or `Testbeam`). Okay, now copy the LArEventReading section of code and paste it underneath the `<!-- GLOBAL SETTINGS -->` block of the `$MY_TEST_AREA/LArReco/settings/PandoraSettings_Neutrino_DUNEFD.xml` file. You should have this (Event (Geometry) file name will definitely (likely) be different to mine...).

```
<pandora>
    <!-- GLOBAL SETTINGS -->
    <IsMonitoringEnabled>true</IsMonitoringEnabled>
    <ShouldDisplayAlgorithmInfo>false</ShouldDisplayAlgorithmInfo>
    <SingleHitTypeClusteringMode>true</SingleHitTypeClusteringMode>

    <!-- ALGORITHM SETTINGS -->
    <algorithm type = "LArEventReading">
        <EventFileNameList>/Users/isobelmawby/viktorEvents/stillToFix/1/Event483.xml</EventFileNameList>
        <GeometryFileName>/Users/isobelmawby/Pandora/LArReco/geometry/PandoraGeometry_DUNEFD.xml</GeometryFileName>
        <SkipToEvent>0</SkipToEvent>
        <UseLArCaloHits>false</UseLArCaloHits>
    </algorithm>
    
    <!-- ALGORITHM SETTINGS -->
    <algorithm type = "LArPreProcessing">
        <OutputCaloHitListNameU>CaloHitListU</OutputCaloHitListNameU>
        <OutputCaloHitListNameV>CaloHitListV</OutputCaloHitListNameV>
        <OutputCaloHitListNameW>CaloHitListW</OutputCaloHitListNameW>
        <FilteredCaloHitListName>CaloHitList2D</FilteredCaloHitListName>
        <CurrentCaloHitListReplacement>CaloHitList2D</CurrentCaloHitListReplacement>
    </algorithm>

    <!-- TwoDReconstruction -->
    <algorithm type = "LArClusteringParent">
        <algorithm type = "LArTrackClusterCreation" description = "ClusterFormation"/>
        <InputCaloHitListName>CaloHitListU</InputCaloHitListName>
        <ClusterListName>ClustersU</ClusterListName>
        <ReplaceCurrentCaloHitList>true</ReplaceCurrentCaloHitList>
        <ReplaceCurrentClusterList>true</ReplaceCurrentClusterList>
    </algorithm>

etc...

```
 
Now when we run Pandora, we will use type the command '$MY_TEST_AREA/WorkshopContent/bin/PandoraWorkshop -i $MY_TEST_AREA/WorkshopContent/settings/PandoraSettings_Neutrino_DUNEFD.xml -n 1' into our terminal. 

If, you now see the line `Unable to find file  PandoraBdt_v03_15_02.xml in any path specified by environment variable FW_SEARCH_PATH` it is because you (like me) have forgotten to add `export FW_SEARCH_PATH=$MY_TEST_AREA/LArMachineLearningData:$FW_SEARCH_PATH` to your setup.sh script. So add it in, close your terminal and run `source setup.sh` (this should solve your problem, if not check typos!).