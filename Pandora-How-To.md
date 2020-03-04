Under construction

# Reconstruction options

When running `PandoraInterface` you specify the chosen reconstruction option with the `-r` flag. For example:

`PandoraInterface -r AllHitsNu`

The options specified here act to define external parameters within a standalone Pandora environment that are normally set when running in the larsoft environment. The following table shows which options are set in the various reconstruction options.

| Reco option | AllHitsCosmicReco | Stitching | CosmicHitRemoval | Slicing | NeutrinoReco | CosmicReco | SliceId |
| ----------- |:-----------------:|:---------:|:----------------:|:-------:|:------------------:|:--------------:|:-------:|
| Full | x | x | x | x | x | x | x |
| AllHitsCR | x | x |  |  |  |  |  |
| AllHitsNu |  |  |  |  | x |  |  |
| CFRemHitsSliceCR | x | x | x | x |  | x |  |
| CFRemHitsSliceNu | x | x | x | x | x |  |  |
| AllHitsSliceCR |  |  |  | x |  | x |  |
| AllHitsSliceNu |  |  |  | x | x |  |  |