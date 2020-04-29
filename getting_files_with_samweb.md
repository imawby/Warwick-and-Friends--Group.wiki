This is a work in progress and will likely merge with the details provided by James!

# Finding where the files you need are stored

First, you should determine the definition name for the data set you want to use - see the links on the wiki home page. You'll want to be logged onto a Fermilab system at this point. Source the DUNE setup and setup `samweb` and `ifdh`:

```
source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh
setup sam_web_client
setup ifdhc
```

`samweb` lets you find files and query their metadata, `ifdh` (the `c` at the end of the setup name is correct) lets you copy them.

From here, I shall assume that we're interested in the ProtoDUNE SP Production 2 data driven MC (space charge on), but the process will remain the same for any data set, it's just the names that will change at each step. For this data set, the definition name is `PDSPProd2_MC_7GeV_reco_sce_datadriven`. Execute the following command (piping to `head -n 1` just picks out the first file listed, as that's all we need for now:

`samweb list-definition-files PDSPProd2_MC_7GeV_reco_sce_datadriven | head -n 1`

This should return the file `PDSPProd2_protoDUNE_sp_reco_p6GeV_35ms_sce_datadriven_23739153_61_f2c209d1-2dcf-4f7d-8641-9701606c0964.root`, so we can now look for the location of this file:

`samweb locate-file PDSPProd2_protoDUNE_sp_reco_p6GeV_35ms_sce_datadriven_23739153_61_f2c209d1-2dcf-4f7d-8641-9701606c0964.root`


