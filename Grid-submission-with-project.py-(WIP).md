# Overview

Project.py is a python script that acts as an interface to the Fermilab batch system. In order to submit an array of jobs with project.py, you need:
1. An xml file, where all the job parameters are specified
1. The project.py syntax to submit the jobs and get diagnostic information upon completion
1. The jobsub client syntax to monitor the status of ongoing jobs
1. Understanding different storage volumes at Fermilab

These aspects are dealt with in the next sections.

# Xml file structure

The xml file structure consists of different sections.

## Header
The first section of the xml is a **header** of the form:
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
The following two lines start and end the project element, and all the project elements need to be specified between them:

```
<project name="&name;">
</project>
```

Further project-related parameters to be specified:

```
<!-- Group -->
<group>dune</group>                            <!--The experiment name-->
<!-- Project size -->
<numevents>250000</numevents>                  <!--For a gen job, this is the total nr. of events to be made; else, set to number larger then nr. of files to be processed-->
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

Alternatively, if you want the jobs to run using a custom version of the software that you have installed locally, you can make a tarball of it and specify it in the above block. The following line should replace the <tag> and <qual> lines:

`<local>/pnfs/dune/resilient/users/mbrunett/name.tar</local>` 

Note that in the example above the tarball is stored on _resilient_. Jobs can access this volume quickly - however, it should **not** be used to store the output of jobs, or the logfiles (a descriptions of the different storage volumes at Fermilab is [here](https://cdcvs.fnal.gov/redmine/projects/fife/wiki/Understanding_storage_volumes)).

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

And some options that can be specified in the stage block:


`<inputlist>/path/to/input/list</inputlist> `

`<initsource>/path/to/init/script</initsource>`

```
<fcl>/path/to/fcl/file1</fcl>
<fcl>/path/to/fcl/file2</fcl>
```

`<outdir>&path;/&name;_reco</outdir>`

`<workdir>&path;/&name;_work_reco</workdir>`

`<jobsub>--memory=5000 --expected-lifetime=10h --disk=20GB</jobsub>`

`<numjobs>10000</numjobs>`


Further information is available [here](https://cdcvs.fnal.gov/redmine/projects/larbatch/wiki/User_guide), and the full list of options is in the [header of the script](https://cdcvs.fnal.gov/redmine/projects/larbatch/repository/revisions/develop/entry/scripts/project.py)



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

# The Jobsub client syntax

# Moving from project.py to POMS

A [user guide](https://cdcvs.fnal.gov/redmine/projects/project-py/wiki/Project-py_guide) exists to convert project.py xml files to POMS campaign files.

# The batch monitoring website

# List of useful links
[Project.py overview, submission options and xml file structure](https://cdcvs.fnal.gov/redmine/projects/larbatch/wiki/User_guide)

[Understanding the different storage volumes at Fermilab](https://cdcvs.fnal.gov/redmine/projects/fife/wiki/Understanding_storage_volumes)

[The jobsub client syntax for monitoring jobs](https://cdcvs.fnal.gov/redmine/projects/jobsub/wiki/Using_the_Client)

[Batch monitoring website (Grafana)](https://fifemon.fnal.gov/monitor/d/000000185/fifemon-home?orgId=1)