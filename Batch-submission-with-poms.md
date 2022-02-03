There are four key components to running a POMS campaign:

1. Specifying the setup scripts (if needed)
2. Specifying a POMS configuration
3. Setting up a POMS campaign
4. Providing an authentication proxy

We'll go through each in turn, but will note now that authentication proxies periodically expire, so while any given configuration and campaign should remain stable over time, new proxies will need to be provided periodically.

## Setup scripts
If you are running with a custom tarball, then you will need to consider a couple of different setup scripts. If you are running with a standard release using no custom code, you probably won't need these files.

For grid jobs using a custom tarball you will need to provide a setup_env.sh file. This file handles details such as setting up the DUNE environment and your custom code, and setting any environment variables. Typically, you can define a setup_env.sh file in your top level mrb directory (the one containing the localProducts, src and build folders) with the following contents, which should cover most use cases:

```
source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh
source ${INPUT_TAR_DIR_LOCAL}/setup-grid
mrbslp
export FW_SEARCH_PATH=.:$FW_SEARCH_PATH
export FHICL_FILE_PATH=.:$FHICL_FILE_PATH
```

This is hopefully all pretty familiar. The first line sets up the DUNE experiment environment. The second line may look a little different, this is equivalent to running the setup script in your localProducts folder when running interactively on a DUNE GPVM. The INPUT_TAR_DIR_LOCAL environment variable is defined on the grid node as the location in which your tarball is extracted, assuming you used dropbox (which you should, and is the method used in the example cfg file discussed below). setup-grid is a file that doesn't exist by default, this will be covered below. The third line is the usual post-build linking step, and finally the exports ensure that the current working directory is the first place to look for XML, fhicl files, etc.

The setup-grid script is something you will need to create by copying the standard setup script in the localProducts folder to the top-level mrb directory and then make some changes. Let's say your top-level mrb directory is `/dune/app/users/<you>/work/MyCustomCode`, if you go to the end of the setup script you'll see a block of code setting various MRB environment variables via setenv. You'll also notice a lot of references to your local mrb directory `/dune/app/users/<you>/work/MyCustomCode`, sometimes followed by the src, or localProducts directory. These absolute paths need to change, because the grid nodes won't be able to find them. Essentially you should replace each instance of `/dune/app/users/<you>/work/MyCustomCode` with `${INPUT_TAR_DIR_LOCAL}` to ensure that the grid node knows to look inside your extracted tarball (some of these variables are unlikely to be used, but it makes sense to change all of them). Be sure to reetain the src and localProducts directory references wherever relevant. Now you just need to ensure your tarball has the appropriate structure and everything should work. What is the appropriate structure? Essentially you should ensure that setup_env.sh, setup-grid.sh and any custom fcl or XML files, for example, are in the top-level directory and then make your tarball via

`tar czf my_tar_ball.tar.gz localProducts* setup_env.sh setup-grid.sh *.xml *.fcl`

substituting whatever name you like for the tarball. Don't use the make_tarball.sh helper script, as it doesn't produce the structure POMS expects.

## POMS configuration file
Any POMS campaign runs based on the default settings provided in a configuration file which you'll maintain on FNAL systems, most likely somewhere in /dune/app/users/<username>. For the purpose of this guide, there is an example configuration file: [dunefd_hd_reco.cfg](https://github.com/imawby/Warwick-Group/blob/master/dunefd_hd_reco.cfg), which will be used to give an overview of settings, and the things you'll want to change in your own configuration file. Various settings can be overridden when defining the campaign in step 2. We'll gloss over many settings which you shouldn't ever need to touch.

The first thing you'll notice is the **global** block, which defines a number of parameters to be used later in the configuration. When we set up the campaign you'll see that any of these settings can be overridden by accessing the relevant variable via `global.<setting>`. It should be noted, there is nothing special about the placeholder `override_me`, it is merely there to emphasise that these settings should be specified in the campaign, rather than hard-coded here.

`version` represents the dunetpc version you want to use, for example `v09_32_00`, and `quals` is the associated qualifier, e.g. `e20:prof`. `fclfile` is the FHiCL file that you want to pass to the `lar` executable and `outdir` is where you want to write any output (typically somewhere in `/pnfs/dune/scratch/users/<username>`). The parameters `tarname` and `tardir` represent the path to your tarball if you're supplying one, either for full custom code, or maybe just custom fcl or XML. It is recommended that you use a tarball even if you only have custom fcl and/or XML because the Rapid Code Distribution Service should reduce the probability that jobs fail due to fcl files, for example, not being accessible on a grid node for any reason. In this example, a standard codebase is assumed, with custom fcl (and XML). When manually creating a tarball for custom fcl and XML, rather than the more general custom code tarball as used for project.py submissions, you should ensure these custom files are in the tar within a folder with the same name as the tarball, as the RCDS will extract these files into this folder. So, if your tarball is called `my_tarball.tar.gz`, then the custom files should be in a `my_tarball` folder inside the tar. If using a custom tarball, create that tarball according to the method outline in the project.py submission guide.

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

You shouldn't need to touch the values in the **env_pass** block, and most values in the **submit** are similarly standard, handling running on nodes both at Fermilab and off site with the singularity container, and specifying auto release settings for when your jobs hit wall time or memory limits. Things like wall time, memory and auto release settings are things you may want to change. Based on what you know about your job, you may want to edit them here, or you can override them in the usual way (discussed in the campaign creation section) via `submit.<setting>`. Note, in this example we specify 2000MB of memory, 5GB of disk and a 12 hour lifetime, your job may be different. In general, you pick these values to cover 95\% of your jobs, and the remaining 5\% that just take that bit longer or need more memory can be handled by `FERMIHTC_GraceMemory` and `FERMIHTC_GraceLifetime`, which respectively request additional memory (in MB) and additional lifetime (in seconds), here an extra 2000MB and an extra 21600 seconds. You can tweak these values to suit what you think might be required.

The next interesting block is **job_setup**. The key potential differences here come from whether or not you are running via tarball or a standard LArSoft stack. The latter is assumed in this case and `source_1` and `setup_1` are set accordingly and need not be touched for running dunetpc:

```
source_1 = /cvmfs/%(experiment)s.opensciencegrid.org/products/%(experiment)s/setup_%(experiment)s.sh
setup_1 = %(experiment)stpc %(version)s -q %(quals)s
```

If you want to run via a tarball you'll want to comment out the lines above and uncomment **one of the lines** (suitably updated)

```
source_1    = ${INPUT_TAR_DIR_LOCAL}/setupMay2021Tutorial-grid.sh
source_2    = ./may2021tutorial/localProducts_larsoft_%(version)s_e19_prof/setup-grid
```

of course, these examples are referring to the DUNE computing tutorial example, so you'll need to adjust paths and filenames to match your tarball (the first example if the setup script is inside the tarball, the second example if it isn't). As you may be able to tell from the paths, the script referred to here is essentially the usual local products script your told to run in each new session for your mrb development area, but with some minor modifications to accommodate grid running. See the [DUNE Computing Tutorial](https://dune.github.io/computing-training-202105/12-code-makeover-day3/index.html) for details (in a future version I'll provide a full description).

`multifile` is needed if you are running a single campaign with multiple stages where outputs from one stage need to become inputs to the next, e.g. detsim and reco rather than just reco, otherwise it can be left as False.

The first `prescript` declaration can be left alone. You only actually need the second instance if you want to write pndr files in your job, but it doesn't hurt to have it there even if you don't plan to write pndrs. You should be able to access this file with the existing path, but you may wish to copy this XML file to your own persistent area to have a copy. The third and fourth (or more) instances may need updating depending on custom file content and ensure that these files are soft linked (**not copied**) to the node working directory, where the FHICL_FILE_PATH and FW_SEARCH_PATH values specified in the exports above will ensure they can be found:

```
prescript_3 = ln -s ${INPUT_TAR_DIR_LOCAL}/%(fclfile)s .
prescript_4 = ln -s ${INPUT_TAR_DIR_LOCAL}/run_std.fcl .
```

You can omit/replace/add to these lines as required for your particular job (you could also copy custom Pandora XML files in a similar way). In this case, these fcl files provide the updated fcl settings for writing pndr files and to run reco from the MCC11 detsim files, which use a different geometry to the state of the art DUNE FD simulation/reconstruction chain.

This particular configuration was only setup to read one input file per job, if you want multiple files per job (as you often will), you should set `ifdh_art = True` instead of the current `False`.

The **sam_consumer** block should be fine with the default settings if you are only processing one file per job, otherwise you may wish to alter or override the `sam_consumer.limit` setting to match the number of files you want in each job. The **executable** block contains the `lar` command to run (note, with POMS, unlike project.py, you are not restricted only to the `lar` executable).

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

The POMS interface can be accessed [here](https://pomsgpvm01.fnal.gov/poms/index/dune/analysis/), where you'll be able to access, among many other things, the list of campaigns.

![Campaigns](https://github.com/imawby/Warwick-Group/blob/master/campaigns.png)

You'll see the relevant campaign highlighted in the Figure above, and also, to the right (not shown in the image) a column for cloning a campaign so that you don't have to start from scratch. If you click on the campaign it will take you to its corresponding stages

![POMS stages](https://github.com/imawby/Warwick-Group/blob/master/stages.png)

Clicking the reco stage here will take you to the campaign stage page from which you are able to run jobs and also edit the stage under the **Actions** box. You can see for the **Job Type** and **Launch/Setup** blocks I've actually just used some generic configurations that Ken Herner set up, these should be fine for most jobs, so they won't be discussed further here.

The interesting part is the Campaign Stage:

![Campaign stage](https://github.com/imawby/Warwick-Group/blob/master/the_campaign.png)

via the edit option you will be able to change the parameters listed here, but it's hopefully clear that most of these options are those mentioned in the configuration section above. In particular, when you open up the editor you will be able to access the **Parameter Overrides**:

![Campaign edit](https://github.com/imawby/Warwick-Group/blob/master/campaign_edit.png)

Notice that for the overrides the key begins with `-O` and is followed by the block the setting belongs to from the configuration file (e.g. `global`) and then the particular parameter to override, the value is, of course, simply what you want this parameter to be, rather than that defined in the configuration file. Take care over the requirement for spaces or not between keys and values (avoid spaces where keys end in `=`).

Hopefully you recognise all of the parameters from the global block - note, I don't actually use the tarball related settings in my job, but indicative values are given as a guide. The output directory is within `/pnfs/dune/scratch/` - this is usually where you want your output to go (never `resilient` for example), but remember files in this area do get deleted eventually, so if you want to keep your outputs, be sure to move them to a permanent file store.

A few parameters that may be new to you are

```
submit.n_files_per_job
submit.dataset
job_setup.ifdh_art
```

As this configuration uses a samweb definition list we need to specify a dataset. Here we use a POMS variable `%(dataset)s` to refer to the Dataset variable that we specify in one of the fields for the stage, as seen in one of the above figures: `chappell_DUNEFD_reco_single` in this case, so replace this with a suitable definition for your use case. The number of files per job determines how the various files specified in a definition list should be distributed across separate jobs. In this example, the dataset only has one file, but if it had 100, say, we might want to run 5 files per job to generate 20 output files each with 500 events in them (assuming running over the full 100 events per file).

Finally, `job_setup.ifdh_art` will likely be needed for most jobs, so it should probably be set as it is here.

## Providing an authentication proxy

In order to run grid jobs the batch system needs to know how to login as you. This is based on your voms-proxy. The steps are quite straight forward; you may already be familiar with generating a voms-proxy, but there are a couple of extra steps required to make your proxy usable by POMS. In the first instance, login to a Fermilab GPVM and get a kerberos ticket via the usual `kinit` command if you haven't already done so.

Now we need to generate the initial voms-proxy, which you can do via the command:

```
kx509
```

This will generate a certificate with some default settings. You can see what those default settings are by issuing the command `voms-proxy-info -all`, which will return something like this:

```
subject   : /DC=org/DC=cilogin/C=US/O=Fermi National Accelerator Laboratory/OU=People/CN=<your name>/CN=UID:<your  id>
issuer    : /DC=org/DC=cilogin/C=US/O=CILogon Silver CA 1
identity  : /DC=org/DC=cilogin/C=US/O=CILogon Silver CA 1
type      : unknown
strength  : 2048 bits
path      : /tmp/x509up_u56471
timeleft  : 167:59:50
key usage : Digital Signature, Key Enciperment, Data Encipherment
```

**You can't use this proxy as is**. It has two issues. The first issue is the time until the certificate expires is too long. POMS will only accept certificates with up to 120 hours of lifetime, whereas this is generated with 168 hours. So, we need to update the proxy to address this. For this we can run `voms-proxy-init -noregen -rfc -voms dune:/dune/Role=Analysis -valid 120:00`. Note we've also specified our role, and set the certificate type to be RFC compliant. If you rerun the `voms-proxy-info -all` command you should now see updated information. A few things will have changed and there will likely be some extra lines too, but the key detail is the lifetime remaining should now be a little less than 120 hours. With this updated certificate, we can now address the second problem; its name. We'll want to copy the certificate specified by the `path` in the `voms-proxy-info` command output to some location on our local system, from where we will upload the certificate to POMS. On your local system be sure you have a kerberos ticket and then execute the following command, replacing the two instances of `<your username>` and also `<path to certificate>` with the values appropriate to your case. **Important: Make sure you scp the file from the dunegpvm that you created the certificate on - the certificate is created in the /tmp directory, which is unique to the gpvm upon which the certificate was generated!**:

```
scp <your username>@dunegpvm01.fnal.gov:<path to certificate> kx509_voms_dune_Analysis_<your username>
```

The certificate must have this specific name, or it will not work. Having copied this file locally, we can upload to POMS. On the left-hand side of the POMS interface you should see a **User Data** section including **Uploaded Files**. If you navigate to Uploaded Files you'll see a page similar to the following:

![Campaign stage](https://github.com/imawby/Warwick-Group/blob/master/proxy.png)

Though you likely won't have any files here the first time you do this. Upload the certificate and you should be good to go. As generated above, the certificate is good for 5 days, so any jobs you execute within that lifetime can use this certificate. Once it expires, delete the proxy from POMS via this page, generate a new proxy as above, and upload that. That's everything!