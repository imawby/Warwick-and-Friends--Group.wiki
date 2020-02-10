# What is LibTorch and why do we care?
LibTorch is a C++ library providing facilities to allow your C++ code to run the inference step of a neural network created using PyTorch. Having a C++-based inference step allows neural network solutions to be integrated into the Pandora multi-algorithm approach. 
# The simple option
The PyTorch team do provide pre-built binaries of LibTorch that you can build against if your system environment is compatible with the build. If this is an option, [download](https://pytorch.org/) the appropriate build and link against that. Unfortunately, at the time of writing, on Warwick's SCRTP platform the version of GLIBC available is too old for modern LibTorch builds, so we have to build TorchLib ourselves.
# Another fairly simple option
The PyTorch team do provide instructions for building from source, also accessible at the link above. The recommended approach relies on the availability of Conda, and if you have an environment where Conda is present and you need to build from source, follow the instructions at the link above. Unfortunately, Conda is not currently available on Warwick's SCRTP.
# Warwick-compatible build from source
The final option, which should work on the SCRTP is rather more involved, but if you follow the instructions below, it should work on the SCRTP (and anywhere else that has something approaching a sensible Python installation - I've only tested this for Python 3, but I'm not aware of any reason this won't work on Python 2 if you need to use this version.

1. Preparatory steps
To build LibTorch you will need a few prerequisites in your Python installation, for which you should set up a virtual environment, rather than attempting to update the standard Python installation, which is likely to break everything.