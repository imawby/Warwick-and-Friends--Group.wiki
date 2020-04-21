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

In progress...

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
The final step is to trigger the CI build itself, for which you need the details of the dunetpc feature branch you want to test against and the Pandora feature branch to be tested...

## Concrete example

`trigger --cert ${CI_CERT} --build-delay 0 --revisions "dunetpc@feature/jahmed_HitWidths PandoraPFA/LArContent>larpandoracontent@feature/larpandoracontent_v03_16_00" --force-platform slf7 --quals "e19:prof" --workflow dunetpc_wf --jobname dune_ci`