Under construction

# Reconstruction options

When running `PandoraInterface` you specify the chosen reconstruction option with the `-r` flag. For example:

`PandoraInterface -r AllHitsNu`

The options specified here act to define external parameters within a standalone Pandora environment that are normally set when running in the larsoft environment. The following table shows which options are set in the various reconstruction options. Note the following abbreviations: shouldRunAllHitsCosmicReco (AHCR), shouldRunStitching (ST), shouldRunCosmicHitRemoval (CHR), shouldRunSlicing (SL), shouldRunNeutrinoRecoOption (NRO), shouldRunCosmicRecoOption (CRO) and shouldPerformSliceId (SI).

| Reco option | AHCR | ST | CHR | SL | NRO | CRO | SI |
| ----------- |:-----------------:|:---------:|:----------------:|:-------:|:------------------:|:--------------:|:-------:|
| Full | x | x | x | x | x | x | x |
| AllHitsCR | x | x |  |  |  |  |  |
| AllHitsNu |  |  |  |  | x |  |  |
| CFRemHitsSliceCR | x | x | x | x |  | x |  |
| CFRemHitsSliceNu | x | x | x | x | x |  |  |
| AllHitsSliceCR |  |  |  | x |  | x |  |
| AllHitsSliceNu |  |  |  | x | x |  |  |

# Continuous Integration tests

First, ssh into one of the dunegpvms. Next, to set up the CI system, you'll need to run the following commands to get a proxy required by CI tests and validation workflow to access files from dCache and submit jobs:

```
source /cvmfs/fermilab.opensciencegrid.org/products/common/etc/setups.sh
kinit
setup cigetcert
cigetcert -s fifebatch.fnal.gov
voms-proxy-init -noregen -rfc -voms dune:/dune/Role=Analysis
```
Next you can setup the CI system itself:
```
setup lar_ci
CI_CERT=/tmp/ci_cert.pem
kx509 -o ${CI_CERT}
```
The final step is to trigger the CI build itself, for which you need the details of the dunetpc feature branch you want to test against and the Pandora feature branch to be tested. There are a handful of [options](https://cdcvs.fnal.gov/redmine/projects/lar_ci/wiki/How_to_trigger_the_default_CI_build) that can be passed when triggering the CI. The standard options for us are:
```
--cert ${CI_CERT}
--build-delay 0
--force-platform slf7
--quals "e19:prof"
--workflow dunetpc_wf
--jobname dune_ci
```
These options, respectively, set the certificate you obtained earlier, reduce the default 900s build delay to zero, set the platform to Scientific Linux 7 (worth periodically checking the link above for any changes to this), the usual setup qualifiers, so update this as appropriate, the CI [workflow](https://cdcvs.fnal.gov/redmine/projects/lar_ci/wiki/LArCI_Workflows) and a suitable job name.

The remaining option of interest is the `revisions` option, which is the key thing we need to change each time. This is where you specify the branches being tested. For the dunetpc branch, the format is just `dunetpc@<feature to test against>`, whereas the Pandora-specific branches need a slightly different specification to reflect the different github repository. The CI system assumes a base URL of [github.com](github.com), so we need only provide the relative URL as, for example `PandoraPFA/LArContent` and then the feature can be specified in the form `>larpandoracontent@<feature to test>`. All of the repositories relevant to the test can be specified within double quotes, separated by spaces as the argument to `revisions` (in general, we'll only need to specify dunetpc and larpandoracontent branches). So, in general we have:

```
`trigger \
   --cert ${CI_CERT} \
   --build-delay 0 \
   --force-platform slf7 \
   --quals "e19:prof" \
   --workflow dunetpc_wf \
   --jobname dune_ci \
   --revisions "dunetpc@<feature> PandoraPFA/LArContent>larpandoracontent@<feature>"`
```
and as a concrete example we have:
```
`trigger \
   --cert ${CI_CERT} \
   --build-delay 0 \
   --force-platform slf7 \
   --quals "e19:prof" \
   --workflow dunetpc_wf \
   --jobname dune_ci \
   --revisions "dunetpc@feature/jahmed_HitWidths PandoraPFA/LArContent>larpandoracontent@feature/larpandoracontent_v03_16_00"`
```