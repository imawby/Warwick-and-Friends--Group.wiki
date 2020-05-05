Under construction

# Reconstruction options

When running `PandoraInterface` you specify the chosen reconstruction option with the `-r` flag. For example:

`PandoraInterface -r AllHitsNu`

The options specified here act to define external parameters within a standalone Pandora environment that are normally set when running in the larsoft environment. The following table shows which options are set in the various reconstruction options. Note the following abbreviations: shouldRunAllHitsCosmicReco (AHCR), shouldRunStitching (ST), shouldRunCosmicHitRemoval (CHR), shouldRunSlicing (SL), shouldRunNeutrinoRecoOption (NRO), shouldRunCosmicRecoOption (CRO) and shouldPerformSliceId (SI).

| Reco option | AHCR | ST | CHR | SL | NRO | CRO | SI |
| ----------- |:-----------------:|:---------:|:----------------:|:-------:|:------------------:|:--------------:|:-------:|
| Full | x | x | x | x | x | x | x |
| AllHitsCR | x | x |  |  |  |  |  |
| AllHitsNu |  |  |  |  | x |  |  |
| CFRemHitsSliceCR | x | x | x | x |  | x |  |
| CFRemHitsSliceNu | x | x | x | x | x |  |  |
| AllHitsSliceCR |  |  |  | x |  | x |  |
| AllHitsSliceNu |  |  |  | x | x |  |  |

***
# Accessing the Pandora event display in the LArSoft environment

By default, the Pandora event display is turned off when running in the LArSoft environment, this section describes the procedure for accessing it. This will assume you have a local copy of dunetpc and that you are running in a directory $MRB_TOP/test. The most reliable way to ensure that the xml and fcl files you want to run with are the ones that actually get used is to copy the relevant files into $MRB_TOP/test and update your FW_SEARCH_PATH with

`export FW_SEARCH_PATH=.:$FW_SEARCH_PATH`

which ensures that the working directory is the first place that will be searched for your XML files (the FHICL_FILE_PATH should already have `.` as the first directory, but this is worth checking too and updating in the same manner if needed). You can find the standard Pandora configuration files corresponding to your larsoft version in `$MRB_TOP/srcs/dunetpc/dune/DUNEPandora/scripts` and the main reco fcl files in the appropriate sub-directories of `$MRB_TOP/srcs/dunetpc/fcl`. In this example we'll be working with the 1x2x6 geometry of DUNEFD, and so will perform the following copy operations:

```
cp $MRB_TOP/srcs/dunetpc/dune/DUNEPandora/scripts/PandoraSettings_*_DUNEFD.xml .
cp $MRB_TOP/srcs/dunetpc/fcl/dunefd/reco/standard_reco_dune10kt_1x2x6.fcl .
```

We only need to change the process name in the fcl file (assuming we'll be running over a fully reconstructed Art ROOT file), so `process_name: Reco` will become `process_name: Reco2`, or some suitable alternative other than `Reco`.

We then want to edit the `PandoraSettings_Master_DUNEFD.xml` to turn on the monitoring, and I'll also note another potentially useful, though not necessarily mandatory, change.

Very early in the XML file you should see the line:

`<IsMonitoringEnabled>false</IsMonitoringEnabled>`

Change this to true. In principle, that's it, you should now see an event display pop up showing the input hits and subsequently the output PFOs. However, if you want to be able to produce event displays with MC info (or run validation) by adding visual monitoring within the `PandoraSettings_Neutrino_DUNEFD.xml`, you need to ensure that MC particles are passed to the worker instances, you can do this by adding the following two tags to the end of the LArMaster algorithm block:

```
<PassMCParticlesToWorkerInstances>true</PassMCParticlesToWorkerInstances>
<InputMCParticleListName>Input</InputMCParticleListName>
```

Now you can run the larsoft reconstruction in the usual way:

`lar -c standard_reco_dune10kt_1x2x6.fcl -s <art root filename> [any other arguments you want]`

***
# Creating PNDR files from ROOT reco files

Sadly for us, the standard reconstruction doesn't produce pndr files alongside the ART ROOT files, so we have to make them. A number of datasets have already been through this process and can be found in `/storage/dune` within the appropriate `*_samples` folders. However, if the events you are looking for aren't available there are a small number of steps you can take to make them yourself. This will be a minimal guide based on fully reconstructed ROOT files. This could be optimised to avoid repeating some reconstruction steps unnecessarily. This guide will also assume you've copied the ROOT files you need to Warwick SCRTP, if you're not sure how to do this, check out James' [SAMWeb guide](https://github.com/imawby/Warwick-Group/wiki/SAMWeb).

Setup larsoft in the usual way:

```
source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh
setup dunetpc <vXX_YY_ZZ> -q <profile>
```

We only need to edit a suitable fcl file, so you should copy the relevant fcl file to your working directory (and ensure that your `FHICL_FILE_PATH` starts with `.`). Now this file should be edited in three places. First, you need to add the Pandora writer to the list of `producers`, it doesn't really matter where, but it probably makes sense to put it just before the other pandora modules (e.g. `pandora: @local::dunefd_pandora`). The line to add in the `producers` block is:

`pandoraWriter:      @local::dune_pandorawriter`

Next, the writer needs to be called in the `reco` block. This line can be added just before the existing pandora reco (the writer is independent of the other pandora modules):

```
pandoraWriter,                             # <- add the pandoraWriter here
pandora, pandoraTrack, pandoraShower,      # <- already in the fcl file
```

Next, you want to ensure that the linecluster module results are used for the hits for the writer. If you search for `#Pandora configurations` you can add the following line anywhere within this block:

`physics.producers.pandoraWriter.HitFinderModuleLabel: "linecluster"`

Finally, because we're working from a fully reconstructed ROOT file, we can't reuse the standard `process_name` (Reco), so we should edit the `process_name` at the start of the fcl file. You can change this to anything you like, but here I'll suggest

`process_name: RecoPW`

With all of that done, you can now run larsoft in the usual way:

`lar -c <your fcl file> -s <your root file> -n <number of events>`

and you should now get a Pandora_Events.pndr file (and corresponding geometry file) output at the end of this run (which, if you didn't optimise anything and run over the typical 100-500 events, will take a while).

***
# Continuous Integration tests

First, ssh into one of the dunegpvms. Next, to set up the CI system, you'll need to run the following commands to get a proxy required by CI tests and validation workflow to access files from dCache and submit jobs:

```
source /cvmfs/fermilab.opensciencegrid.org/products/common/etc/setups.sh
kinit
setup cigetcert
cigetcert -s fifebatch.fnal.gov
voms-proxy-init -noregen -rfc -voms dune:/dune/Role=Analysis
```
Next you can setup the CI system itself:
```
setup lar_ci
CI_CERT=/tmp/ci_cert.pem
kx509 -o ${CI_CERT}
```
The final step is to trigger the CI build itself, for which you need the details of the dunetpc feature branch you want to test against and the Pandora feature branch to be tested. There are a handful of [options](https://cdcvs.fnal.gov/redmine/projects/lar_ci/wiki/How_to_trigger_the_default_CI_build) that can be passed when triggering the CI. The standard options for us are:
```
--cert ${CI_CERT}
--build-delay 0
--force-platform slf7
--quals "e19:prof"
--workflow dunetpc_wf
--jobname dune_ci
```
These options, respectively, set the certificate you obtained earlier, reduce the default 900s build delay to zero, set the platform to Scientific Linux 7 (worth periodically checking the link above for any changes to this), the usual setup qualifiers, so update this as appropriate, the CI [workflow](https://cdcvs.fnal.gov/redmine/projects/lar_ci/wiki/LArCI_Workflows) and a suitable job name.

The remaining option of interest is the `revisions` option, which is the key thing we need to change each time. This is where you specify the branches being tested. For the dunetpc branch, the format is just `dunetpc@<feature to test against>`, whereas the Pandora-specific branches need a slightly different specification to reflect the different github repository. The CI system assumes a base URL of [github.com](github.com), so we need only provide the relative URL as, for example `PandoraPFA/LArContent` and then the feature can be specified in the form `>larpandoracontent@<feature to test>`. All of the repositories relevant to the test can be specified within double quotes, separated by spaces as the argument to `revisions` (in general, we'll only need to specify dunetpc and larpandoracontent branches). So, in general we have:

```
trigger \
   --cert ${CI_CERT} \
   --build-delay 0 \
   --force-platform slf7 \
   --quals "e19:prof" \
   --workflow dunetpc_wf \
   --jobname dune_ci \
   --revisions "dunetpc@<feature> PandoraPFA/LArContent>larpandoracontent@<feature>"
```
and as a concrete example we have:
```
trigger \
   --cert ${CI_CERT} \
   --build-delay 0 \
   --force-platform slf7 \
   --quals "e19:prof" \
   --workflow dunetpc_wf \
   --jobname dune_ci \
   --revisions "dunetpc@feature/jahmed_HitWidths PandoraPFA/LArContent>larpandoracontent@feature/larpandoracontent_v03_16_00"
```