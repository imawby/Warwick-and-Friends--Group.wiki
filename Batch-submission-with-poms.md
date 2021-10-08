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