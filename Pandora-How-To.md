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

In progress