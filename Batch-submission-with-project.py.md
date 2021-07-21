# Overview

Project.py is a python script that acts as an interface to the Fermilab batch system. In order to submit an array of jobs with project.py, you need:
1. An xml file, where all the job parameters are specified
1. The project.py syntax to submit the jobs and get diagnostic information upon completion
1. The jobsub client syntax to monitor the status of ongoing jobs
1. Understanding different storage volumes at Fermilab

These aspects are dealt with in the next sections.
An example xml file (to be adapted according to need) can be found [here](https://github.com/imawby/Warwick-Group/blob/master/ExampleProjectPyRecoAna.xml).

# Xml file structure

The xml file structure consists of different sections.

## Header
The first section of the xml is a header of the form:
```
<?xml version="1.0"?>                                  <!--The xml version. Do not change this line-->
<!DOCTYPE project [                                    <!--The document type. Do not change this line-->
<!ENTITY file_type "montecarlo">                       <!--Aliases, that can be used in the rest of the xml. Define any at your convenience-->
<!ENTITY run_type "physics">                           <!--Aliases-->
<!ENTITY release "v09_17_01">                          <!--Aliases-->
<!ENTITY name "projectName">                           <!--Aliases-->
<!ENTITY path "/pnfs/dune/persistent/users/mbrunett">  <!--Aliases-->
]>
```

## Project block
The following two lines start and end the project element, and all the project sub-elements/configurations need to be specified between them:

```
<project name="&name;">
</project>
```

Further project-related parameters to be specified:

```
<!-- Group -->
<group>dune</group>                            <!--The experiment name-->
<!-- Project size -->
<numevents>250000</numevents>                  <!--For a gen job, this is the total nr. of events to be made; else, set to number larger then nr. of events to be processed-->
<!-- Operating System -->
<os>SL7</os>                                   <!--Comma separated list of allowed batch OS-->
<!-- Batch resources -->
<resource>DEDICATED,OPPORTUNISTIC</resource>   <!--The jobsub resources-->
```

The LArSoft configuration:
```
<!-- Larsoft information -->
<larsoft>
  <tag>&release;</tag>           <!--We are using here the 'release' alias defined in the header!-->  
  <qual>e19:prof</qual>          <!--In this and the above line, we specify the release and qualifiers-->
</larsoft>
```

Alternatively, if you want the jobs to run using a custom version of the software that you have installed locally, you can make a tarball of it and specify it in the above block. The following line should replace the _tag_ and _qual_ lines:

`<local>/pnfs/dune/resilient/users/YOURUSERNAME/tarballname.tar</local>` 

Note that in the example above the tarball is stored on _resilient_. Jobs can access this volume quickly - however, it should **not** be used to store the output of jobs, or the logfiles (a description of the different storage volumes at Fermilab is [here](https://cdcvs.fnal.gov/redmine/projects/fife/wiki/Understanding_storage_volumes)).

A handy command, to be run inside the directory with your custom dev, can be used to make a tarball:

`make_tarball.sh name.tar`

You can then move/copy it to resilient.

## Stage blocks

A project can consist of different stages, e.g. a generation stage, a g4 stage, a detsim stage and a reco stage.
However the possibilities are not limited to these four: you can create a stage for any kind of job you need to run.
All stage configuration is included between lines of the form:

```
<stage name="gen">
</stage>
```

Below are some options that can be specified in the stage block.


A path to the list of input files for this stage of the job (if this is not the first stage, can use the `files.list` that is created in the output directory of the previous stage - or even not specifiy the option at all, in which case the output from the previous stage is pipelined to this stage):

```
<inputlist>/path/to/input/list</inputlist>     
```

A path to an initialisation script where, for example, you can copy over your custom PandoraSettings xml files, or anything else needed for the specific jobs:

```
<initsource>/path/to/init/script</initsource>
```

The fcl files to be run by this stage. If more than one is specified, they will be executed in the order in which they appear. Note that this means that you can run the gen, g4, detsim, reco and analysis, or any subset of these, in the same stage. This is useful if you don't need the intermediate output, or want to monitor the jobs in a step-wise manner:

```
<fcl>/path/to/fcl/file1</fcl>
<fcl>/path/to/fcl/file2</fcl>
```

The directory for the output of this stage. In this directory, a sub-directory will be created for each submitted job, with the ID of the job as its name. In the example below, the aliases defined in the header are used:

```
<outdir>&path;/&name;_reco</outdir>
```

The work directory, accessed interactively at job submission. At the end of the job, it will contain a tar with input files, fcl, scripts etc.:

```
<workdir>&path;/&name;_work_reco</workdir>
```

As output and work directories, the persistent or scratch volumes are recommended. Note that the quota on persistent is limited quota, while on scratch it is not, but the latter has a finite lifetime -  for more information, see [here](https://cdcvs.fnal.gov/redmine/projects/fife/wiki/Understanding_storage_volumes).

The jobsub options, such as the requested memory in MB, expected lifetime and disk space:

```
<jobsub>--memory=5000 --expected-lifetime=10h --disk=20GB</jobsub>
```

This tag can also be used to specify a singularity container (this is recommended):

```
<jobsub> -l '+SingularityImage="/cvmfs/singularity.opensciencegrid.org/fermilab/fnal-wn-sl7:latest"' --append_condor_requirements='(TARGET.HAS_SINGULARITY=?=true)' </jobsub>
```

The number of jobs to submit for this stage. Note that this element could be specified among the project options, too. Stage options override project options.

```
<numjobs>10000</numjobs>
```

## Using samweb definitions as input

Project.py can make use of samweb. In order to use a samweb definition as input to a specific stage, replace the `<inputlist>/path/to/input/list</inputlist>` line with:

```
  <inputdef>nameofdefinition</inputdef>
```
When running over a samweb definition, the `<numevents>1</numevents>` parameter does not represent anymore the total number of events to process, but the number of events per job. It is possible to leave the number of events as a high number, and then limit the number of files per job in the stage, with the option:

```
<maxfilesperjob>MAXFILESPERJOB</maxfilesperjob>
```

The rest of the options are the same.

Using samweb with project.py is handy, as project.py pre-stages the files to be processed.


***


Further information is available [here](https://cdcvs.fnal.gov/redmine/projects/larbatch/wiki/User_guide), and the full list of options is in the [header of the script](https://cdcvs.fnal.gov/redmine/projects/larbatch/repository/revisions/develop/entry/scripts/project.py), or by typing `project.py --help`.


# Project.py job submission syntax

In order to access project.py, do:

`source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh`

And then setup a dunetpc release in the usual way, e.g.:

`setup dunetpc v09_17_01 -q e19:prof`

The syntax to submit a job is:

`project.py --xml path/to/xml --stage nameofstage --submit`

Once the jobs have finished running, the output of each, together with a log tarball, is saved in a directory named with the job id number. All the job directories are saved in the output directory specified in the xml file.

In order to untar all the logs, and get summary diagnostic information, such as how many jobs succeeded, printed on screen, you can run the command:

`project.py --xml path/to/xml --stage nameofstage --check`

For a full list of available commands, including how to resubmit failed jobs, refer to the [redmine wiki page](https://cdcvs.fnal.gov/redmine/projects/larbatch/wiki/User_guide).

# Submitting jobs offsite

Perhaps FermiGrid is really busy, or maybe a specific site is broken. To specify where to send your jobs add, for example,  

``
--site FermiGrid,Lincoln,UConn-HPC,FZU,SURFsara,CERN,WSU-GRID,London_Brunel,CCIN2P3,Colorado,SGrid,BNL,Lancaster,Bristol,CA_Victoria,CIEMAT,JINR_CLOUD,Liverpool,London,London_QMUL,Manchester,NIKHEF,NotreDame,PIC,PuertoRico,RAL
``

to the submission command. It is very important that there are no spaces in the above list.

# The Jobsub client syntax

Once you have successfully submitted your jobs, you can monitor their status using the `jobsub_q` command, which wraps the underlying batch system HTCondor commands. In order to have an overview of all of the jobs of a specific user, do:

```
jobsub_q --user=username
```
This will tell you the status of your jobs, e.g. R (running), I (idle) or H (held). There are reasons why your jobs could be held (e.g. if the job exceeds the requested resources). You can get more info about a specific job by doing:

```
jobsub_q --better-analyze --jobid 8726466.8@jobsub03.fnal.gov
```

Where `8726466.8@jobsub03.fnal.gov` should be replaced by the full job id you are interested in.

If you wish to kill a specific job, a cluster of your jobs, or all of your jobs, you can use one of the following commands:

```
jobsub_rm --jobid=3035805.9993@jobsub01.fnal.gov
jobsub_rm --jobid=3035805.@jobsub01.fnal.gov
jobsub_rm --user=mbrunett
```
More information on each of these commands can be obtained with --help, e.g. `jobsub_q --help`, or on the [redmine wiki](https://cdcvs.fnal.gov/redmine/projects/jobsub/wiki/Using_the_Client).

# The batch monitoring website

In addition to `jobsub_q`, you can check the status of your ongoing jobs, and also access the submission history, on the Grafana-based [FIFE Batch Monitoring website](https://fifemon.fnal.gov/monitor/d/000000185/fifemon-home?orgId=1). Note in particular the `user batch history`,  'Job cluster summary', `Why isn't my job running` and `Why are my jobs held?` tabs.

# Moving from project.py to POMS

A [user guide](https://cdcvs.fnal.gov/redmine/projects/project-py/wiki/Project-py_guide) exists to convert project.py xml files to POMS campaign files.

# List of useful links
[Project.py overview, submission options and xml file structure](https://cdcvs.fnal.gov/redmine/projects/larbatch/wiki/User_guide)

[Understanding the different storage volumes at Fermilab](https://cdcvs.fnal.gov/redmine/projects/fife/wiki/Understanding_storage_volumes)

[The jobsub client syntax for monitoring jobs](https://cdcvs.fnal.gov/redmine/projects/jobsub/wiki/Using_the_Client)

[Batch monitoring website (Grafana)](https://fifemon.fnal.gov/monitor/d/000000185/fifemon-home?orgId=1)