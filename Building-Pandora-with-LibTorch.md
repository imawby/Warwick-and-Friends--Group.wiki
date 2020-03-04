# What is LibTorch and why do we care?
LibTorch is a C++ library providing facilities to allow your C++ code to run the inference step of a neural network created using PyTorch. Having a C++-based inference step allows neural network solutions to be integrated into the Pandora multi-algorithm approach. 
# The simple option
The PyTorch team do provide pre-built binaries of LibTorch that you can build against if your system environment is compatible with the build. If this is an option, [download](https://pytorch.org/) the appropriate build and link against that. Unfortunately, at the time of writing, on Warwick's SCRTP platform the version of GLIBC available is too old for modern LibTorch builds, so we have to build TorchLib ourselves.
# Another fairly simple option
The PyTorch team do provide instructions for building from source, also accessible at the link above. The recommended approach relies on the availability of Conda, and if you have an environment where Conda is present and you need to build from source, follow the instructions at the link above. Unfortunately, Conda is not currently available on Warwick's SCRTP.
# Warwick-compatible build from source
The final option, which should work on the SCRTP is rather more involved, but if you follow the instructions below, it should work on the SCRTP (and anywhere else that has something approaching a sensible Python installation - I've only tested this for Python 3, but I'm not aware of any reason this won't work on Python 2 if you need to use this version.

1. Preparatory steps

   To build LibTorch you will need a few prerequisites in your Python installation, for which you should set up a virtual environment, rather than attempting to update the standard Python installation, which is likely to break everything. First, you will need to install virtualenv:

   `pip3.6 install --user virtualenv`

   Next, add the location of `virtualenv` to your `PATH` variable **for this session only**. Don't add it to your `.bashrc` file, you'll only need this when creating new environments and adding it to your path may interfere with the main Python installation:

   `export PATH=$PATH:~/.local/bin/`

   Pick a directory where you want to install your local Python environment (this can be pretty much anywhere, but you may want to do this in your project directory to clearly associate this Python environment with a specific project, or alternatively, create a folder for Python environments in general). In this directory, create an environment called `torchenv`:

   `virtualenv torchenv`

   Each of the above steps are one-time operations, you shouldn't need to run them again (unless you want to create a new Python environment, in which case you should just run the last two steps, with a suitable alternative name for your new environment.

2. Activating your environment

   In each new session in which you want to use (or update) your Python environment, you'll need to activate it. I'll assume your new environment was setup in the directory `$PYENV` and that you did call it `torchenv`. You can activate this environment via:

   `source $PYENV/torchenv/bin/activate`

   At this point you can confirm that your new installation is the version of Python that will run:

   `which python`

   `which pip`

   Hopefully this will point to something in `$PYENV/torchenv`. Note that scripts like `dune_setup.sh` will override your environment, so if you do run this setup, be sure to reactivate your Python environment afterwards, if you want to use it (typically the CVMFS version is fine, you only need this Python version for the LibTorch build process).

3. The actual LibTorch build

   Now you'll want to choose a location for your LibTorch install. Probably inside your project directory again. You will need `cmake 3.5+` for this, if you get it via the usual CVMFS setup, you'll need to reactivate your Python environment, as noted above.

   Get the PyTorch source code, checkout the relevant version (v1.4.0 is the latest at the time of writing) and then update all the submodules (this is an important step that will need to follow any checkout).

   `git clone https://github.com/pytorch/pytorch.git --recursive`

   `cd pytorch`

   `git checkout v1.4.0`

   `git submodule update --init --recursive`

   Next you need to set a number of environment variables. Note that CUDA and NNPACK are set to zero, because, at the moment, we want a CPU-only build (this may change in the future, in which case, just set them to 1):

   `USE_OPENCV=1`

   `BUILD_TORCH=ON`

   `CMAKE_PREFIX_PATH="$PYENV/torchenv/bin/"`

   `USE_CUDA=0`

   `USE_NNPACK=0`

   Now you need to ensure your Python environment has a number of required modules installed. When you checked out PyTorch it should have created a `pytorch` folder which covers most of the requirements for LibTorch, except the MKL BLAS library, which it assumed would be provided by Conda:

   `pip install -r pytorch/requirements.txt`

   `pip install mkl`

   `pip install mkl-include`

   Now we're ready to build LibTorch (this will take a while):

   `cd pytorch`

   `python ../tools/build_libtorch.py`

   Hopefully, this worked and you now have LibTorch built on the SCRTP!

   Now we need to update the dependencies section of the `LArContent` `CMakeLists.txt`. You should add

   `if(TORCHLIB)`

   `find_package(Torch REQUIRED)`

   `   set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} ${TORCH_CXX_FLAGS}")`

   `   include_directories(${TORCH_INCLUDE_DIRECTORIES})`

   `   link_libraries(${TORCH_LIBRARIES})`

   `endif()`

   Next, when building `LArContent` you'll need to update your call to `cmake` to include the command line argument (this version assumes that you checked out PyTorch into your project directory, defined in `$MY_TEST_AREA`):

   ` -DCMAKE_PREFIX_PATH="${MY_TEST_AREA}/pytorch/torch/share/cmake"`

   and you'll also want to add an extra command line option to the `cmake` call to tell it you want to link against LibTorch:

   ` -DTORCHLIB=ON`

   That should be everything to get Pandora built with LibTorch support.