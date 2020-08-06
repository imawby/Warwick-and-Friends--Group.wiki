Log into your cern lxplus account, taking care to enable the graphics forwarding:
> ssh -Y yourusername@lxplus.cern.ch

Make a working directory, for example in `/afs/cern.ch/work/yourinitial/yourusername/private`.

> source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh

Install Pandora, but skip monitoring by setting `-DPANDORA_MONITORING=OFF` in the CMake step. There is also no need to clone/compile PandoraMonitoring, and set PandoraMonitoring path in the CMake flags.

To be able to use vtune:
> source /cvmfs/projects.cern.ch/intelsw/psxe/linux/all-setup.sh