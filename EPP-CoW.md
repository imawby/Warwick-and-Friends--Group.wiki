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

This script assigns the arguments passed from the previous script to `$job` and `$mom`. The script then creates a (randomly named) temporary directory on the worker node's local disk and assigns the name to the `$tdir` variable. This script then runs `setup.sh` and `env.sh` - I submit from a directory below `$MY_TEST_AREA`, so I need to cd up to run the scripts, which for me happen to contain the standard environment setup that I run to use PandoraInterface (sourcing dune_setup.sh, setting up FW_SEARCH_PATH, etc), so you can replace these steps with whatever you do to setup Pandora, which may not need to change directories. LOOKS LIKE ENVIRONMENT IS PASSED ON TO THE WORKER NODE, SO THIS STEP MAY BE UNNECESSARY IF YOU HAVE ALREADY SETUP THE ENVIRONMENT ON YOUR CSC MACHINE. TESTING AT THE MOMENT.

I then define some convenience variables relating to the file I want to process. In this step I include the two variables passed into the script to identify the specific file to be processed by the current job. I then copy this file to the worker node's local disk - this isn't strictly necessary, but can improve I/O and network performance if your job performs a lot of I/O.

I then create an output directory within this temporary directory and cd to that location to ensure that output from Pandora is written to the node's local disk as well. Doing this means that you'll need to copy any output files from this location back to a directory on /storage when you're done - this is demonstrated later.

I then run PandoraInterface with any arguments I need, specifying the event file from the node's local disk.

To copy the output back to /storage I cd to the directory from which the job was submitted (you may want to cd somewhere else) and then copy a single output file (you may want to copy more than one file, or perhaps everything in the temporary directory) to the current directory (i.e. the submission directory in my case). If your output filenames are always the same, then you may want to copy to some suitably named sub-directory, or copy to an altered filename (making use of the $job variable for example).

Finally, I delete the temporary directory that was created - this probably shouldn't be necessary, but it guarantees everything gets cleaned up from the local node in a timely manner.

```
#!/bin/bash

job=$1
mom=$2

tdir=$(mktemp -d)

cd ..
source setup.sh
source env.sh
cd $SLURM_SUBMIT_DIR

pndr_dir=<The path to the directory on /storage containing my input files>
pndr_file=<Input filename - this contains ${job} and ${mom} references to get a job-specifc file>
cp ${pndr_dir}/${pndr_file} ${tdir}/

output_dir="${tdir}/run_${job}"
mkdir $output_dir && cd $output_dir

$MY_TEST_AREA/LArReco/bin/PandoraInterface <various arguments> -e ${tdir}/${pndr_file}

cd $SLURM_SUBMIT_DIR
cp ${tdir}/run_${job}/<output_filename> <target_filename>

rm -rf ${tdir}
```