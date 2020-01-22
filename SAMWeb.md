# What is SAMWeb?
SAMWeb is your friendly Fermilab file/dataset curator at Fermilab. SAMWeb can be used to find the location of specific files, list all the files in a samweb definition, and also create samweb definitions for you. 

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
```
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
You can also do this using [xrootd](https://xrootd.slac.stanford.edu). To use xrootd you'll need to setup your security credentials using
```
setup_fnal_security
```
if you've setup your dunetpc work area. This script just does 
```bash
kx509
export EXPERIMENT=dune
export ROLE=Analysis
voms-proxy-init -rfc -noregen -voms dune:/dune/Role=$ROLE -valid 24:00
```

Once you've done that, you can access the xrootd url for files that are stored on dcache, which can provide faster access. To find the xrootd url, simply type in the samweb command
```
samweb get-file-access-url <filename>.root --schema=root
```
So for the example file used above, you get an output
```
root://fndca1.fnal.gov:1094/pnfs/fnal.gov/usr/dune/tape_backed/dunepro/physics/full-reconstructed/2019/mc/out1/PDSPProd2/22/65/48/51/PDSPProd2_protoDUNE_sp_reco_35ms_sce_datadriven_23964456_0_62ead15c-1418-4f45-b0ed-006f8e19b6b9.root
```
You can also localise your samweb command to Fermilab (and so it won't print out locations at CERN for example) using 
```
samweb get-file-access-url <filename>.root --schema=root --location=enstore
```
where `enstore` is Fermilab.

## SAMWeb Definitions
A samweb definiti

***

### What Does SAMWeb Stand For?
SAMWeb stands for integrity, for the preservation of import data files, for ease of access, and for the importance of a well organised life. As for what SAMWeb literally stands for - I can't remember. If you come across the actual definition of SAMWeb then feel free to put it here.