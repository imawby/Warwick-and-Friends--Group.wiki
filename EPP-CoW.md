The EPP group has its own dedicated nodes on the Warwick cluster of workstations (CoW). The following sections provide example bash scripts that can make use of the CoW, using both the 'standard' procedure and the more efficient job array procedure. They also demonstrate how to use the local disk of the node, which can be useful if there is a significant amount of I/O - probably not too problematic for Pandora. Note that memory and cpu-time specifications are purely indicative and will vary depending on your job.

# Standard job submission

## cow_script.sh

This is the main job submission script that issues calls to `sbatch`. Here I request ~2GB memory per CPU (the maximum on the EPP CoW at the time of writing is 3997) and assume each job will be finished within 10 hours. `-p epp` ensures the use of the EPP CoW rather than the broader Warwick CoW taskfarm, though omitting this will simply send the jobs to the standard Warwick taskfarm instead. This example happens to be for ProtoDUNE-SP events and so there is one job for each of 304 pndr files to be looped over and also a specification of the momentum of the events (just one value in this case, so a loop is not strictly necessary), because files are organised by momentum as well:

```
#!/bin/bash

for job in {1..304}; do
    for mom in 7GeV; do
        sbatch -p epp --ntasks=1 --mem-per-cpu=2012 --tmp=1G --time=10:00:00 ./node_script.sh $job $mom
    done
done
```

Notice that a bash script (defined below) is passed to `sbatch`, this script will be executed on the worker node and so allows for additional setup and post-processing around the main job to be executed. The caveat here is that you should pass the SBATCH directives directly to the sbatch command as above, rather than apply them in node_script.sh, where it can be a bit of a headache. Note also that it passes the `$job` and `$mom` variables on to `node_script.sh`.

## node_script.sh

This script assigns the arguments passed from the previous script to `$job` and `$mom`. The script then creates a (randomly named) temporary directory on the worker node's local disk and assigns the name to the `$tdir` variable.

I then define some convenience variables relating to the file I want to process. In this step I include the two variables passed into the script to identify the specific file to be processed by the current job. I then copy this file to the worker node's local disk - this isn't strictly necessary, but can improve I/O and network performance if your job performs a lot of I/O.

I then create an output directory within this temporary directory and cd to that location to ensure that output from Pandora is written to the node's local disk as well. Doing this means that you'll need to copy any output files from this location back to a directory on /storage when you're done - this is demonstrated later.

I then run PandoraInterface with any arguments I need, specifying the event file from the node's local disk.

To copy the output back to /storage, I cd to the directory from which the job was submitted (you may want to cd somewhere else) and then copy a single output file (you may want to copy more than one file, or perhaps everything in the temporary directory) to the current directory (i.e. the submission directory in my case). If your output filenames are always the same, then you may want to copy to some suitably named sub-directory, or copy to an altered filename (making use of the $job variable for example).

Finally, I delete the temporary directory that was created - this probably shouldn't be necessary, but it guarantees everything gets cleaned up from the local node in a timely manner.

```
#!/bin/bash

job=$1
mom=$2

tdir=$(mktemp -d)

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

# Job array submission

If your jobs are run with largely identical parameters (usually true for Pandora), then you can make use of job array submission to improve the efficiency of cluster job management.

Often, the only thing that changes between Pandora job submissions is the input file you choose to run over and as such, Pandora job submissions are typically good candidates for this approach to job submission.

## cow_script.sh

As in the standard case, you split the tasks into two scripts: the script that you run and the script run on the execution node.

```
#!/bin/bash

sbatch -p epp --ntasks=1 --mem-per-cpu=2012 --tmp=1G --time=10:00:00 --array=1-304 ./node_array_script.sh 7GeV
```

Most of the arguments specified are identical to the standard case, but then, instead of looping over a set of variables and submitting a job for each one, you submit every job in a single call by using the the `--array` argument. So, in this case I submit 304 jobs, with task IDs from 1 to 304. The task ID specification is flexible and can take any non-negative integer value, up to some (very large) maximum value determined by the cluster. So, if you want to submit 10 jobs with task IDs for 20-29, you can - you can even specify step sizes like 1-10:2, or individual IDs as comma separated lists (very useful for rerunning specific failed jobs). Note that I now only pass the momentum as an argument, the job variable is now handled by the execution node's script.

## node_script.sh

```
#!/bin/bash

job=$SLURM_ARRAY_TASK_ID
mom=$2

tdir=$(mktemp -d)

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

The execution node script is almost identical to the standard version, but instead of picking up the job ID from a variable passed through, we use an environment variable set by Slurm, specifically `SLURM_ARRAY_TASK_ID`, which contains the task number from the `--array` argument corresponding to the current job. This allows the input file to be varied according to this value and similarly output can be redirected based on this as well.