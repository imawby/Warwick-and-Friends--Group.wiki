# Overview

Project.py is a python script that acts as an interface to the Fermilab batch system. In order to submit an array of jobs with project.py, you need:
1. An xml file, where all the job parameters are specified
1. The project.py syntax to submit the jobs and get diagnostic information upon completion
1. The jobsub client syntax to monitor the status of ongoing jobs
1. Understanding different storage volumes at Fermilab

These aspects are dealt with in the next sections.

# Xml file structure

Further information is available [here](https://cdcvs.fnal.gov/redmine/projects/larbatch/wiki/User_guide), and the full list of options is in the [header of the script](https://cdcvs.fnal.gov/redmine/projects/larbatch/repository/revisions/develop/entry/scripts/project.py)

# Project.py job submission syntax

# The Jobsub client syntax

# Moving from project.py to POMS

# Useful links
[project.py overview, submission options and xml file structure](https://cdcvs.fnal.gov/redmine/projects/larbatch/wiki/User_guide)

[Understanding the different storage volumes at Fermilab](https://cdcvs.fnal.gov/redmine/projects/fife/wiki/Understanding_storage_volumes)

[The jobsub client syntax for monitoring jobs](https://cdcvs.fnal.gov/redmine/projects/jobsub/wiki/Using_the_Client)

[Batch monitoring website (Grafana)](https://fifemon.fnal.gov/monitor/d/000000185/fifemon-home?orgId=1)