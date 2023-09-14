# Development with Containers

This is written from the perspective of someone who has used containers for development
work, not from someone who has used containers extensively and knows all the ins and
outs of certain performance and best-practises.

First, a quick line on what and why. A container is essentially a virtual machine. When
you are inside of it, your are effectively running a different operating system, which
has a lot of advantages. It lets you avoid issues like "Well it works on my machine", as
the container should be identical, down to every dependency, across multiple machines.
It also helps, as is the case here, when you are on a newer or unsupported OS, such as
Rocky 9 or say a Mac, to have a container of say CentOS or similar, which is much more
supported by HEP software. Software running in a CentOS container should be identical to
running on a GPVM etc (and containers are used for all grid jobs!).

So, on the Warwick machines, you should have access to the `apptainer` command on the
Rocky9 machines, which is a way of running containers (like Docker + other such
technologies). You can quickly check that just by querying the help for it: `apptainer
--help`. You should get some help text, not any errors.

The most useful way to use `apptainer` is by starting up a shell inside one of the FNAL
provided containers, which this should talk you through. In the most basic terms, you
just need to run `apptainer shell` and give it a path to a container to use, which
luckily are easily available via CVMFS.

A basic example would be:

```
apptainer shell /cvmfs/singularity.opensciencegrid.org/fermilab/fnal-wn-sl7\:latest/

# You could also think about putting something like this in your ${HOME}/.bashrc
# Add this line, the either run `source ${HOME}/.bashrc` or close and re-open your
# shell, then running `devShell` should automatically start the container.
alias devShell="apptainer shell /cvmfs/singularity.opensciencegrid.org/fermilab/fnal-wn-sl7\:latest/"
```

To launch the latest SL7 container config from Fermilab, though there is other available
containers in the same CVMFS location
(`/cvmfs/singularity.opensciencegrid.org/fermilab`). You can use `Ctrl-D` or type `quit`
to leave the container.

Technically, at this point you are done! Your current shell is an SL7 shell, and you can
develop inside it as normal. However, there is a few other things you should know about
to effectively work with a container.

## The Container File System

The biggest thing you will likely run into is that the container has its own virtual
file system, separate to the host system. What this means in practice, is that your
files may not be available by default.

However, you can tell your container to mount folders to your container, effectively
making them accessible in the container. The default config is setup to mount your home
folder, and a bunch of other bits like whatever folder you were in when you ran
`apptainer shell`, and some system folders (`/sys, /proc, /tmp` etc).

You will likely want to add a bunch more of your own bindings, and the way you do that
is as follows:

```
# You can also just use -B as short for --bind
apptainer shell --bind /cvmfs/:/cvmfs /cvmfs/singularity.opensciencegrid.org/fermilab/fnal-wn-sl7\:latest/
```

That tells `apptainer` to mount `/cvmfs/` to `/cvmfs` in the container: i.e. you tell it
what you want to mount and where to mount it. You'll likely want to mount CVMFS inside
the container, just so you have access to it, and can load and run software from it as
normal.

You can provide multiple bindings, either separated by a comma or just repeating the
binding flag. If you omit the destination, the destination will be the same in the
container (i.e. `/cvmfs/` would become `/cvmfs/`, `/storage/dune` would become
`/storage/dune`), making the commands a bit shorter.

```
singularity shell -B /cvmfs/,/storage/dune,/storage/epp2/phsnjz /cvmfs/singularity.opensciencegrid.org/fermilab/fnal-wn-sl7\:latest/
```

I would recommend playing around, finding which areas you need to get mounted to work
effectively, and then putting the whole bind command into the `APPTAINER_BINDPATH`
environment variable, which means it will be automatically applied to every container,
every time, saving you the hassle.

To achieve that, just put something like this in your `${HOME}/.bashrc` then save and
run `source ${HOME}/.bashrc`:

```
export APPTAINER_BINDPATH="/cvmfs/,/storage/dune,/storage/epp2/phsnjz"
```

Finally, the actual documentation around mounts in containers can be found here:
[https://apptainer.org/docs/user/main/bind_paths_and_mounts.html](https://apptainer.org/docs/user/main/bind_paths_and_mounts.html)

## GPUs

GPUs are fully supported inside of containers, you just need to ensure that you pass the
`--nv` flag when starting the container. I couldn't quickly see any environment flag you
can set to always use a GPU, but you could likely setup a shell alias to deal with that.

## Using the container

If you've set it up as outlined here, with an alias in your `.bashrc`, as well as the
mount string environment variable, your normal development process should just look like
this:

```
# First, run the alias to start a shell in the container
devSetup

# You are now in the container, with everything you want mounted etc!
# Run normal setup / build commands as you'd expect...
source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh
setup dunesw ...
lar ...
mrb ...
...

# When finished, you could just close the terminal if you want, or either press Ctrl-D
# or
quit
```

You can always check if you are actively in a container by checking the various
environment variables it sets up, when you are inside a container. For example: `echo
$APPTAINER_NAME` should print `fnal-wn-sl7:latest` or whatever the name of the container
you are in is.
