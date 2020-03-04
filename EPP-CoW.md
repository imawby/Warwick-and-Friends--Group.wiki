In progress...

The EPP group has its own dedicated nodes on the Warwick cluster of workstations (CoW). The follow two blocks represent example bash scripts that can make use of the CoW and in particular use the local disk of the node, which can be useful if there is a significant amount of I/O - probably not too problematic for Pandora.

## cow_script.sh

This is the main job submission script that issues calls to `sbatch`. Here I request ~4GB memory per CPU (the maximum on the EPP CoW at the time of writing) and assume each job will be finished within 10 hours. `-p epp` ensures the use of the EPP CoW rather than the broader Warwick CoW taskfarm. This example happens to be for ProtoDUNE-SP events and so there is one job for each of 304 pndr files to be looped over and also a specification of the momentum of the events (just one value in this case, so a loop is not strictly necessary), because files are organised by momentum as well:

```
#!/bin/bash

#SBATCH --ntasks=1
#SBATCH --mem-per-cpu=3997
#SBATCH --time=10:00:00

for job in {1..304}; do
    for mom in 7GeV; do
        sbatch -p epp ./node_script.sh $job $mom
    done
done
```

Notice that a bash script (defined below) is passed to `sbatch`, this script will be executed on the worker node and so allows for additional setup and post-processing around the main job to be executed. Note also that it passes the `$job` and `$mom` variables on to `node_script.sh`.

## node_script.sh

This script assigns the arguments passed from the previous script to `$job` and `$mom`

```
#!/bin/bash

job=$1
mom=$2

tdir=$(mktemp -d)
```