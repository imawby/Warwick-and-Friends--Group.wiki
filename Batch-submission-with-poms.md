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