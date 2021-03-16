# Overview

Project.py is a python script that acts as an interface to the Fermilab batch system. In order to submit an array of jobs with project.py, you need:
1. An xml file, where all the job parameters are specified
1. The project.py syntax to submit the jobs and get diagnostic information upon completion
1. The jobsub client syntax to monitor the status of ongoing jobs
1. Understanding different storage volumes at Fermilab

These aspects are dealt with in the next sections.

# Xml file structure

The xml file structure consists of different sections.

First, a **header** section, of the form:
```
<?xml version="1.0"?>                                  #The xml version. Do not change this line
<!DOCTYPE project [                                    #The document type. Do not change this line
<!ENTITY file_type "montecarlo">                       #Aliases, that can be used in the rest of the xml. Define any at your convenience
<!ENTITY run_type "physics">                           #Aliases
<!ENTITY release "v09_17_01">                          #Aliases
<!ENTITY name "projectName">                           #Aliases
<!ENTITY path "/pnfs/dune/persistent/users/mbrunett">  #Aliases
]>
```
The following two lines start and end the project element, and all the project elements need to be specified between them:

```
<project name="&name;">
</project>
```

Further information is available [here](https://cdcvs.fnal.gov/redmine/projects/larbatch/wiki/User_guide), and the full list of options is in the [header of the script](https://cdcvs.fnal.gov/redmine/projects/larbatch/repository/revisions/develop/entry/scripts/project.py)



# Project.py job submission syntax

In order to access project.py, do:

`source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh`

And then setup a dunetpc release in the usual way, e.g.:

`setup dunetpc v09_17_01 -q e19:prof`

# The Jobsub client syntax

# Moving from project.py to POMS

A [user guide](https://cdcvs.fnal.gov/redmine/projects/project-py/wiki/Project-py_guide) exists to convert project.py xml files to POMS campaign files.

# List of useful links
[project.py overview, submission options and xml file structure](https://cdcvs.fnal.gov/redmine/projects/larbatch/wiki/User_guide)

[Understanding the different storage volumes at Fermilab](https://cdcvs.fnal.gov/redmine/projects/fife/wiki/Understanding_storage_volumes)

[The jobsub client syntax for monitoring jobs](https://cdcvs.fnal.gov/redmine/projects/jobsub/wiki/Using_the_Client)

[Batch monitoring website (Grafana)](https://fifemon.fnal.gov/monitor/d/000000185/fifemon-home?orgId=1)