Log into your cern lxplus account, taking care to enable the graphics forwarding if you intend to run vtune via GUI:
> ssh -Y yourusername@lxplus.cern.ch

Make a working directory, for example in `/afs/cern.ch/work/yourinitial/yourusername/private`.

> source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh

Install Pandora, but skip monitoring by setting `-DPANDORA_MONITORING=OFF` in the CMake step. There is also no need to clone/compile PandoraMonitoring, and set PandoraMonitoring path in the CMake flags.

To be able to use vtune:
> source /cvmfs/projects.cern.ch/intelsw/psxe/linux/all-setup.sh

Now you should be well setup to run vtune. As mentioned above, there is an option to run vtune with or without the graphic interface. The latter produces a more in-depth report that can be accessed in several ways. Both options are documented below.

# Run vtune via GUI
This option can be launched with the `vtune-gui &` command (the & here allows you to keep using the terminal while the interface is running)

PandoraInterface application and parameters must be specified in the `Launch Application` panel (see picture below). In particular:
1. Specify the path to the application here
1. Specify the parameters here

[[Images/vtune_5.png]]

By clicking on `3`, a new window appears, where the binaries/symbols and source can be specified (see pictures below). The arrow button highlighted by `Start!` in the image above launches the profiling.

[[Images/vtune_1.png]]
[[Images/vtune_2.png]]

When the profiling has finished, a window similar to the one below will open. Here, `Elapsed Time` gives the total time that it took to run the executable, while `Top hotspots` shows the five processes responsible for most of the execution time. An extensive list of processes time usage can be found by navigating either the `Bottom-up`, `Top-down tree` or `Caller/Callee` menus, accessible via the buttons indicated by arrows in the image.

To return to the analysis configuration, click the corresponding button circled in red in the image.

[[Images/vtune_4.png]]

# Run vtune via command-line

This option can be launched via the following command:
> vtune -collect hotspots -knob sampling-mode=sw -- LArReco/bin/PandoraInterface -r AllHitsCR -i LArReco/settings/PandoraSettings_Master_ProtoDUNE.xml -g LArReco/geometry/Pandora_Geometry_DP.xml -e Pandora_Events_0.pndr

Where all of the PandoraInterface parameters should be adapted for the specific job you wan to run.

You can then export the csv file with the results via the command:
> vtune -R hotspots -report-output MyReport.csv -format csv -csv-delimiter tab