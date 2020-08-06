Log into your cern lxplus account, taking care to enable the graphics forwarding:
> ssh -Y yourusername@lxplus.cern.ch

> source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh

Install Pandora, but skip monitoring with `-DPANDORA_MONITORING=OFF` in the CMake step. There is also no need to clone/compile PandoraMonitoring.

To be able to use vtune:
> source /cvmfs/projects.cern.ch/intelsw/psxe/linux/all-setup.sh