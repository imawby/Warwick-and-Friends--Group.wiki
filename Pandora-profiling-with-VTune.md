Log into your cern lxplus account, taking care to enable the graphics forwarding:
> ssh -Y yourusername@lxplus.cern.ch

> source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh

Install Pandora, but skip monitoring with `-DPANDORA_MONITORING=OFF` in CMake step. You also don't need to clone/compile PandoraMonitoring.