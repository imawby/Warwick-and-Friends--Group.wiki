# Quick reference
If you know what SAMWeb is, here's a quick reminder of some key commands. Details of what SAMWeb is follow.

## Getting setup
```
source /grid/fermiapp/products/dune/setup_dune.sh
setup sam_web_client          # Finding files and querying metadata
setup ifdhc                   # Copying files
```

## Finding files and querying metadata
```
samweb list-definition-files <definition list name>`   # List files in a definition list,  e.g. prodgenie_nu_dune10kt_1x2x6_mcc11_lbl_reco
samweb locate-file <filename>                          # Locate a specific file
samweb -e dune get-file-access-url <filename>          # Get a URL for a file that you can use for copying
samweb get-metadata <filename>.root                    # View the metadata for a file
```

## Copying files to local storage
Since the introduction of tokens there is now an extra step post ifdhc setup (see above) to allow transfers to pnfs locations (just once in a session):
```
export IFDH_TOKEN_ENABLE=0
export IFDH_PROXY_ENABLE=1
unset BEARER_TOKEN_FILE
```
Then you can use the following command
```
ifdh cp -D file_to_copy .                         # Copy a file
```

## Creating a dataset that's a subset of an existing dataset
```
samweb -e dune create-definition <new def name> \
   "defname: <existing def name> with limit 100 offset 10" # 100 files from the larger dataset, skipping the first 10
```

## Pre-staging a dataset
```
samweb prestage-dataset --defname=<def name>
```

## Check dataset staging status
```
setup fife_utils
sam_validate_dataset --locality --name <def name> --location=/pnfs/
```
***

# What is SAMWeb?
SAMWeb is your friendly Fermilab file/dataset curator. SAMWeb can be used to find the location of specific files, list all the files in a samweb definition, and also create samweb definitions for you. 

Once you've set-up your working environment on a GPVM, type in `samweb` to get a long list of all the possible things SAMWeb is able to do. If that doesn't work try typing `setup sam_web_client` and then try `samweb` again.

From this long list of possible commands, you'll probably only ever need to use a handful of them: 
```
get-metadata
list-files
locate-file
create-definition
delete-definition
list-definition-files
```
which I'll briefly detail below.


## Finding Files With SAMWeb
SAMWeb's most basic functionality is finding files for the user using the command 
```bash
$ samweb locate-file <filename>.root
```
and samweb will print out all the locations this file might be held. 

So, for example, if we type the command
```
$ samweb locate-file PDSPProd2_protoDUNE_sp_reco_35ms_sce_datadriven_23964456_0_62ead15c-1418-4f45-b0ed-006f8e19b6b9.root
```
we get an output of
```
rucio:np04_pdspprod2_mc
enstore:/pnfs/dune/tape_backed/dunepro/physics/full-reconstructed/2019/mc/out1/PDSPProd2/22/65/48/51(1174@vr7200m8)
```
The `enstore:` indicates the file is stored at Fermilab, and in the directory
```
/pnfs/dune/tape_backed/dunepro/physics/full-reconstructed/2019/mc/out1/PDSPProd2/22/65/48/51/
```
alongside many other data files.

The samweb output may also contain locations outside of Fermilab, which will have their directories prefixed with things like `castor:` `cern-eos:`. These aren't accessible from Fermilab, so can be ignored.

### XRootD
You can also do this using xrootd. To use xrootd you'll need to setup your security credentials using
```
$ setup_fnal_security
```
if you've setup your dunetpc work area. This script just does 
```bash
kx509
export EXPERIMENT=dune
export ROLE=Analysis
voms-proxy-init -rfc -noregen -voms dune:/dune/Role=$ROLE -valid 24:00
```

Once you've done that, you can access the xrootd url for files that are stored on dcache, which can provide faster access. To find the xrootd url, simply type in the samweb command
```bash
$ samweb get-file-access-url <filename>.root --schema=root
```
So for the example file used above, you get an output
```
root://fndca1.fnal.gov:1094/pnfs/fnal.gov/usr/dune/tape_backed/dunepro/physics/full-reconstructed/2019/mc/out1/PDSPProd2/22/65/48/51/PDSPProd2_protoDUNE_sp_reco_35ms_sce_datadriven_23964456_0_62ead15c-1418-4f45-b0ed-006f8e19b6b9.root
```
You can also localise your samweb command to Fermilab (and so it won't print out locations at CERN for example) using 
```bash
$ samweb get-file-access-url <filename>.root --schema=root --location=enstore
```
where `enstore` is Fermilab.

### Metadata
You can also get the metadata for a file with SAMWeb using 
```bash
$ samweb get-metadata <filename>.root
```
Using the example file from before, we get an output of
```
                File Name: PDSPProd2_protoDUNE_sp_reco_35ms_sce_off_23514739_0_2a1dc978-5e17-49fe-8863-1121f8da54bd.root
                  File Id: 35433522
              Create Date: 2019-09-06T15:43:06+00:00
                     User: dunepro
              Update Date: 2019-09-06T16:14:46+00:00
              Update User: dunepro
                File Size: 1935457041
                 Checksum: enstore:103562874
                           adler32:840a3e7b
           Content Status: good
                File Type: mc
              File Format: artroot
                    Group: dune
                Data Tier: full-reconstructed
              Application: art reco v08_27_01
              Event Count: 10
              First Event: 991
               Last Event: 1000
               Start Time: 2019-09-06T14:47:45+00:00
                 End Time: 2019-09-06T15:42:47+00:00
              Data Stream: out1
      art.file_format_era: ART_2011a
  art.file_format_version: 13.0
          art.first_event: 991.0
           art.last_event: 1000.0
         art.process_name: Reco
             art.run_type: physics
            beam.momentum: 1.0
            beam.polarity: 1
            DUNE.campaign: PDSPProd2
   DUNE.production_status: final
      DUNE_MC.beam_energy: 1.0
    DUNE_MC.detector_type: protoDUNE SP
DUNE_MC.electron_lifetime: 3ms
      DUNE_MC.liquid_flow: no
     DUNE_MC.space_charge: yes
     DUNE_MC.with_cosmics: 1
           MC.liquid_flow: no
          MC.space_charge: yes
          MC.with_cosmics: 1
                     Runs: 23387439.0001 (physics)
                  Parents: PDSPProd2_protoDUNE_sp_detsim_p1GeV_35ms_sce_datadriven_23387439_99_76185e5f-e162-41b8-96d1-d7ac9d514e2c.root
```
The important lines of information in this output, at least for the end analyser, are most likely to be
```
                File Type: mc
                Data Tier: full-reconstructed
              Application: art reco v08_27_01
              Event Count: 10
              First Event: 991
               Last Event: 1000
            DUNE.campaign: PDSPProd2
      DUNE_MC.beam_energy: 1.0
    DUNE_MC.detector_type: protoDUNE SP
DUNE_MC.electron_lifetime: 3ms
     DUNE_MC.space_charge: yes
                     Runs: 23387439.0001 (physics)
```
This tells me there are 10 events in this file from run 23387439, SCE is turned on, the events are in ProtoDUNE-SP, the beam momentum, it's fully reconstructed, and which MCC campaign it is from. Knowing the first and last event in the file is also handy if you want to find specific events to single out.

### Finding Lists of Files
Being able to get the location and metadata for a file is all very handy, unless of course you don't have a file. So to get files, we can ask SAMWeb to list files that fit a set of criteria using the `list-files` command.

The `list-files` command will take a string of data conditions, and then return you a list of files that fulfil all of the conditions. Some handy conditions are
```
    file_type: detector, mc 
     run_type: protodune-sp, protodune-dp
    data_tier: raw, full-reconstructed, detector-simulated
  data_stream: physics, cosmics, commissioning, calibration, test
beam.momentum: X.X
DUNE.campaign: MCC11, MCC10, PDSPProd2
      version: v07_08_00_03, v07_08_00_04, v08_03_00
```

So for example you could do a search for all the PDSPProd2 files at 2GeV and fully reconstructed with
```
$ samweb list-files "file_type mc and data_tier full-reconstructed and DUNE.campaign PDSPProd2 and beam.momentum 2.0 and DUNE_MC.space_charge yes"
```
And we get back a long list of filenames which belong to these conditions.

## SAMWeb Definitions
A SAMWeb definition is simply assigning a name to a group of 1 or more files that you might want grouped together. You then use SAMWeb definitions to submit multiple files to the grid to be run on.

If you run the command
```
$ samweb list-definitions
```
you'll be given back a list of the current 37,127 SAMWeb definitions available (as of 22/01/2020). You can also filter this command by group
```
$ samweb list-definitions --group=dune
```
to see the 28,947 SAMWeb definitions made by people on DUNE. Or you could also filter by user like
```
$ samweb list-definitions --user=jpillow
```
to see the 1,613 SAMWeb definitions I have.

Now that we can see definitions, let's take a look at what files it has grouped together. We'll take one of my SAMWeb definitions - `jpillow_mcc11_prod2_1GeV_sce_setTest`. A short note here, you'll notice that my definitions begin with my Fermilab username, this is general practice to follow when creating SAMWeb definitions. 

So lets list the files in this definition
```
$ samweb list-definition-files jpillow_mcc11_prod2_1GeV_sce_setTest
```
which returns the output
```
PDSPProd2_protoDUNE_sp_reco_35ms_sce_off_23477359_0_bb42a602-24f4-474f-ab96-e56553195869.root
PDSPProd2_protoDUNE_sp_reco_35ms_sce_off_23503890_0_36071db6-c065-4999-8ab1-69567053169d.root
PDSPProd2_protoDUNE_sp_reco_35ms_sce_off_23504740_0_adea721d-9d31-4784-b895-1a8c2f0160e9.root
PDSPProd2_protoDUNE_sp_reco_35ms_sce_datadriven_23964456_0_62ead15c-1418-4f45-b0ed-006f8e19b6b9.root
PDSPProd2_protoDUNE_sp_reco_35ms_sce_datadriven_23966119_0_00b6d003-1619-4ee8-b553-3b17322da1ca.root
```
So we can see that this SAMWeb definition contains 5 files, and which ones they are. 

Now to create your own definition all you just need to pass a new SAMWeb definition name along with the argument `file_name` followed by a comma separated list of files you want to be in the SAMWeb definition, like so
```bash
$ samweb create-definition <user>_definition_name "file_name file1.root, file2.root, ....., fileN.root"
```
Note that `file_name` and the list of files must be contained in single or double quotes.

You can also get a short summary of a SAMWeb definition by using the `--summary` argument like
```
$ samweb list-definition-files PDSPProd2_MC_1GeV_reco_sce_datadriven --summary
```
which should return 
```
File count:	9569
Total size:	19332579342772
Event count:	95690
```
which is handy for getting the file and event count in your SAMWeb definition quickly.

For lists of the collaboration SAMWeb definition names you can see [here](https://dune-data.fnal.gov) and [here](https://wiki.dunescience.org/wiki/ProtoDUNE-SP)

Finally, if you decide you no longer want a definition you made around, simply do
```
$ samweb delete-definition definition_name
```


***

### What Does SAMWeb Stand For?
SAMWeb stands for integrity, for the preservation of import data files, for ease of access, and for the importance of a well organised life. As for what SAMWeb literally stands for, it's Serial Access to Metadata.