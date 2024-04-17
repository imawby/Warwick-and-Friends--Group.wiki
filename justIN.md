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

...