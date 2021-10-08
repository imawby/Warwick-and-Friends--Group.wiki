# Under construction

There are three key components to running a POMS campaign:

1. Specifying a POMS configuration
2. Setting up a POMS campaign
3. Providing an authentication proxy

We'll go through each in turn, but will note now that authentication proxies periodically expire, so while any given configuration and campaign should remain stable over time, new proxies will need to be provided periodically.

## POMS configuration file
Any POMS campaign runs based on the default settings provided in a configuration file which you'll maintain on FNAL systems, most likely somewhere in /dune/app/users/<username>. For the purpose of this guide, there is an example configuration file: [dunefd_hd_reco.cfg](https://github.com/imawby/Warwick-Group/blob/master/dunefd_hd_reco.cfg), which will be used to give an overview of settings, and the things you'll want to change in your own configuration file. Various settings can be overridden when defining the campaign in step 2. We'll gloss over many settings which you shouldn't ever need to touch.

The first thing you'll notice is the **global** block, which defines a number of parameters to be used later in the configuration. When we set up the campaign you'll see that any of these settings can be overridden by accessing the relevant variable via `global.<setting>`. It should be noted, there is nothing special about the placeholder `override_me`, it is merely there to emphasise that these settings should be specified in the campaign, rather than hard-coded here.

`version` represents the dunetpc version you want to use, for example `v09_32_00`, and `quals` is the associated qualifier, e.g. `e20:prof`. `fclfile` is the FHiCL file that you want to pass to the `lar` executable and `outdir` is where you want to write any output (typically somewhere in `/pnfs/dune/scratch/users/<username>`). The parameters `tarname` and `tardir` represent the path to your tarball if you're trying to run custom code. In the configuration file provided, a standard codebase is assumed, but the changes needed for a tarball run will be noted as relevant.

```
[global]
group      = dune
experiment = dune
wrapper = file:///${FIFE_UTILS_DIR}/libexec/fife_wrap
version = override_me
quals   = override_me
fclfile = override_me
outdir = override_me
tarname = override_me
tardir = override_me
```

You shouldn't need to touch the values in the **env_pass** block, and most values in the **submit** are similarly standard, handling running on nodes both at Fermilab and off site with the singularity container, and specifying auto release settings for when your jobs hit wall time or memory limits. Things like wall time, memory and auto release settings are things you may want to change. Based on what you know about your job, you may want to edit them here, or you can override them in the usual way (discussed in the campaign creation section) via `submit.<setting>`. Note, in this example we specify 2000MB of memory, 2GB of disk and a 2 hour lifetime, your job may be different. In general, you pick these values to cover 95\% of your jobs, and the remaining 5\% that just take that bit longer or need more memory can be handled by `FERMIHTC_GraceMemory` and `FERMIHTC_GraceLifetime`, which respectively request additional memory (in MB) and additional lifetime (in seconds), here an extra 2000MB and an extra 7200 seconds. You can tweak these values to suit what you think might be required.

The next interesting block is **job_setup**. The key potential differences here come from whether or not you are running via tarball or a standard LArSoft stack. The latter is assumed in this case and `source_1` and `setup_1` are set accordingly and need not be touched for running dunetpc:

```
source_1 = /cvmfs/%(experiment)s.opensciencegrid.org/products/%(experiment)s/setup_%(experiment)s.sh
setup_1 = %(experiment)stpc %(version)s -q %(quals)s
```

If you want to run via a tarball you'll want to comment out the lines above and uncomment **one of the lines**

```
source_1    = ${INPUT_TAR_DIR_LOCAL}/setupMay2021Tutorial-grid.sh
source_2    = ./may2021tutorial/localProducts_larsoft_%(version)s_e19_prof/setup-grid
```

of course, these examples are referring to the DUNE computing tutorial example, so you'll need to adjust paths and filenames to match your tarball (the first example if the setup script is inside the tarball, the second example if it isn't). As you may be able to tell from the paths, the script referred to here is essentially the usual local products script your told to run in each new session for your mrb development area, but with some minor modifications to accommodate grid running. See the [DUNE Computing Tutorial](https://dune.github.io/computing-training-202105/12-code-makeover-day3/index.html) for details (in a future version I'll provide a full description).

`multifile` is needed if you are running a single campaign with multiple stages where outputs from one stage need to become inputs to the next, e.g. detsim and reco rather than just reco, otherwise it can be left as False.

The first 4 `prescript` declarations can be left alone. You only actually need the second instance if you want to write pndr files in your job, but it doesn't hurt to have it there even if you don't plan to write pndrs. You should be able to access this file with the existing path, but you may wish to copy this XML file to your own persistent area to have a copy.

The two lines below are unique to this job and represent custom fcl files needed by the example campaign. You can omit/replace/add to these lines as required for your particular job (you could also copy custom Pandora XML files in a similar way). In this case, these fcl files provide the updated fcl settings for writing pndr files and to run reco from the MCC11 detsim files, which use a different geometry to the state of the art DUNE FD simulation/reconstruction chain

```
prescript_5 = ifdh cp -D root://fndca1.fnal.gov:1094/pnfs/fnal.gov/usr/dune/persistent/users/chappell/run_1x2x6.fcl .
prescript_6 = ifdh cp -D root://fndca1.fnal.gov:1094/pnfs/fnal.gov/usr/dune/persistent/users/chappell/run_std.fcl .
```

This particular configuration was only setup to read one input file per job, if you want multiple files per job (as you often will), you should set `ifdh_art = True` instead of the current `False`.

The **sam_consumer** block should be fine with the default settings. The **executable** block contains the `lar` command to run (note, with POMS, unlike project.py, you are not restricted only to the `lar` executable).

```
[executable]
name  = lar
arg_1 = -c
arg_2 = %(fclfile)s
arg_3 = -n
arg_4 = 5
```

You may wish to edit this with more parameters as necessary, and perhaps override some in the campaign, but here we have a standard run of `lar` with a FHiCL file to run based on our global parameter set earlier, and we're running over 5 events. This last point is, of course, one you will ultimately want to change, quite possibly to `-1` to run over all events, but this is a good starting point to **test your job** and check that it works before submitting large numbers of jobs. Always test a new campaign on a small scale first, or Fermigrid people will shout at you when a thousand jobs all fail. In general, it's also a good idea to do small tests of an existing campaign that hasn't been used in a while in case something has changed before running on a large scale.

The final parts are the **job_output** blocks.

```
[job_output]
addoutput = nu_dune10kt_*_reco.root
rename      = unique
dest      = %(outdir)s
declare_metadata = False
metadata_extractor = json
add_location = False

[job_output_1]
addoutput = Pandora_*.pndr
rename      = unique
dest      = %(outdir)s
declare_metadata = False
metadata_extractor = json
add_location = False

[job_output_2]
addoutput = Pandora_Geometry.xml
#rename      = unique
dest      = %(outdir)s
declare_metadata = False
metadata_extractor = json
add_location = False
```

Note, the final four parameters in each block are identical, this is because we want all of our output files to go to the same destination (which we defined in global), and the final three parameters relate to recording output files in samweb - we're not doing this here, and I haven't actually tried this, but hopefully the edits here if you did want to add your files to samweb are fairly straight forward and are probably referenced in the DUNE computing tutorial linked earlier.

In terms of what we do care about, first, note we have three output blocks here to cover the three types of file we want. `lar` can produce a lot of output files, many of which you probably won't care about, so the nice thing here is we can select only those files we want to retain (rather than the awful tarball output you get from project.py). Here we want the output ART reco file, so our first block pattern matches to this via `addoutput = nu_dune10kt_*_reco.root`, i.e. we know what our output files should be named for this campaign, so we pattern match that to say we want this file to be copied to our output directory. Of course, if we are running many jobs, we want to ensure the uniqueness of the output file, so we also add `rename      = unique` to rename this file with some extra tags to make it unique (this might not be necessary depending on how you define output files in the fcl itself). The second block pattern matches to our pndr files - these are called Pandora_Events.pndr by default, so the unique rename is definitely important here. Finally, we have the geometry file. We only need one instance of this file, which is identical for all such runs, so we need not bother with uniqueness here. So, here, if we submitted 20 jobs, we'd end up with 20 ART root files, 20 Pandora pndr files and 1 Pandora geometry file in our output directory. Nice. If we decided we only want the pndrs and not the ART root files, we could just drop the job_output block for the root files.

And that's it for configuration. There's quite a lot here, but actually not too much you need to change.

## Setting up a POMS campaign

...