justIN manages DUNE workflows on the grid, so you can run jobs at a scale that's not possible/desirable on a GPVM. It can process datasets registered in MetaCat and Rucio, which, at the time of writing, is where all new DUNE productions are going.

There is a justIN tutorial vai the [justIN service](https://justin.dune.hep.ac.uk/docs/tutorials.dune.md) and also an [FD sim/reco tutorial](https://indico.fnal.gov/event/64212/). This page aims to provide a slightly more streamlined set of instructions, but if you want details, follow the tutorials.

# Uploading tokens and proxies to jobsub servers and setting up justIN

You'll need to have run kinit and then you can generated proxies and tokens and upload them to the various jobsub servers. It's recommended to script this somewhere:

```
kx509
voms-proxy-init -noregen -rfc -voms dune:/dune/Role=Analysis -valid 120:00
source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh
source /cvmfs/fermilab.opensciencegrid.org/products/common/etc/setups.sh
setup fife_utils
upload_file --experiment dune --vaulttoken
upload_file --experiment dune --proxy
```

To setup justIN:

```
setup justin
rm -f /var/tmp/justin.session.`id -u`
justin time
```

This last command will request that you authorize the system you're on, follow the instructions provided to do this.

# Submitting jobs to justIN

We'll discuss the jobscript itself below, but under the assumption you already have one, here's a submission script you could write to send your jobs to justIN:

```
INPUT_TAR_DIR_LOCAL=`justin-cvmfs-upload mytarball.tar`
USERF=$USER
FNALURL='https://fndcadoor.fnal.gov:2880/dune/scratch/users'

DATASET="my_rucio_dataset_definition_name"
MQL_QUERY="files from $DATASET skip 0 limit 1 ordered" \

justin simple-workflow \
    --mql "$MQL_QUERY" \
    --jobscript myjob.jobscript \
    --env INPUT_TAR_DIR_LOCAL="$INPUT_TAR_DIR_LOCAL" \
    --env NUM_EVENTS=10 \
    --rss-mb 2000 \
    --wall-seconds 3600 \
    --max-distance 30 \
    --output-pattern "*.pndr:$FNALURL/$USERF"
```

This script assumes you are planning to submit a job using either a custom fcl/XML or custom code, if you're using completely standard code and fcl/XML, you can skip anything that refers to INPUT_TAR_DIR_LOCAL. Otherwise, you'll need to have a tarball containing the relevant combination of fcl/XML, local products and setup scripts (see the tutorials).

USERF tells justIN who you are, while FNALURL specifies the output location for files, in this case, your FNAL scratch space. The DATASET contains the name of whichever Rucio/MetaCat dataset you plan to use for input and MQL_QUERY defines the specific criteria, in this case we are getting 1 file (limit), from the beginning of our specified dataset (skip zero files), strictly ordered for reproducibility. We name the jobscript (see below) and tell justIN where to find the tarball directory, how many events to process per file, and specify a maximum resident set size of 2000MB. The maximum runtime is 3600 seconds, and the max-distance magic essentially says to ensure that only files that are relatively nearby to where the job is running should be accessed (basically, don't go and look in another continent). The output pattern here says we should transfer pndr files to our scratch space.

# The jobscript

Below is an example jobscript file (thanks to Leigh, whose script I stole and adapted). More description will follow when I understand every detail better, and once I've tidied this up to make it easier to work with. Most of it doesn't need editing. The key parts are the specification of FCL_FILE, DUNE_VERSION and DUNE_QUALIFIER, which represent the fcl you want to run for the job, and the version of the DUNE software you want to use. There is also some file renaming that takes place near the end

`mv Pandora_Events.pndr Pandora_Events_${fname}.pndr`

which will likely change for your job. Further potential updates will include allowing for setup of localProducts if using custom code. Expect this script to be streamlined to make this easier/less error prone in the future.

```
#!/bin/bash
# fcl file and DUNE software version/qualifier to be used
FCL_FILE=${FCL_FILE:-$INPUT_TAR_DIR_LOCAL/pndr.fcl}
DUNE_VERSION=${DUNE_VERSION:-v09_81_00d02}
DUNE_QUALIFIER=${DUNE_QUALIFIER:-e26:prof}
FW_SEARCH_PATH=$INPUT_TAR_DIR_LOCAL:$FW_SEARCH_PATH
echo $FW_SEARCH_PATH

# number of events to process from the input file
if [ "$NUM_EVENTS" != "" ] ; then
 events_option="-n $NUM_EVENTS"
fi

# First get an unprocessed file from this stage
did_pfn_rse=`$JUSTIN_PATH/justin-get-file`

if [ "$did_pfn_rse" = "" ] ; then
  echo "Nothing to process - exit jobscript"
  exit 0
fi

# Keep a record of all input DIDs, for pdjson2meta file -> DID mapping
echo "$did_pfn_rse" | cut -f1 -d' ' >>all-input-dids.txt

# pfn is also needed when creating justin-processed-pfns.txt
pfn=`echo $did_pfn_rse | cut -f2 -d' '`
echo "Input PFN = $pfn"

# Setup DUNE environment
source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh

# the xroot lib for streaming non-root files is in testproducts,
# so add it to the start of the path
export PRODUCTS=/cvmfs/dune.opensciencegrid.org/products/dune/testproducts:${PRODUCTS}
setup dunesw "$DUNE_VERSION" -q "$DUNE_QUALIFIER"
export OMP_NUM_THREADS=${JUSTIN_PROCESSORS}

# Construct outFile from input $pfn
now=$(date -u +"%Y-%m-%dT_%H%M%SZ")
Ffname=`echo $pfn | awk -F/ '{print $NF}'`
fname=`echo $Ffname | awk -F. '{print $1}'`

campaign="justIN.r${JUSTIN_WORKFLOW_ID}s${JUSTIN_STAGE_ID}"

(
# Do the scary preload stuff in a subshell!
export LD_PRELOAD=${XROOTD_LIB}/libXrdPosixPreload.so
echo "$LD_PRELOAD"

lar -c $FCL_FILE $events_option "$pfn" > ${fname}_reco_${now}.log 2>&1
)

# Subshell exits with exit code of last command
larExit=$?
echo "lar exit code $larExit"
echo "$pfn" > justin-processed-pfns.txt
mv Pandora_Events.pndr Pandora_Events_${fname}.pndr

ls -lRS

# Create compressed tar file with all log files
tar zcf `echo "$JUSTIN_JOBSUB_ID.logs.tgz" | sed 's/@/_/g'` *.log
exit $larExit
```