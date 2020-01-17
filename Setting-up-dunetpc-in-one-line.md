# Creation/Setup of DUNE Work Areas

If you're anything like me and like having so many bash aliases that after the Christmas break you have to sit down and revise them, then here's a handy bash function to create a version of dunetpc for the first time, and a function that will set it up for subsequent sessions - with you only have to type one little line!

# Where to put the code
The easiest place to put your code will be in the profile file of your home directory - `~/.profile`. This file is run every time you log into the fermilab gpvms.
However, I would suggest keeping this more organised, and having a functions/aliases file that is run by the `.profile` file. Personally I have this file as `.profile_aliases` right alongside my `.profile`, and then simply have the line `source ~/.profile_aliases` in `.profile` to setup all my functions/aliases.

## Creating a DUNE area
The first bash function below will create **and** setup a working dunetpc area for you. You will need to replace `<USER>` with your own fermilab user id. This is normally your first initial followed by your surname - so mine is `jpillow` - however if your last name is long then it may be truncated!

This function also creates the area in `/dune/app`, but it is possible to also have working areas in `/dune/data` and `/dune/data2`. It is also possibly better to create working directories in `/dune/data` as `/dune/app` normally gets quite full a lot of the time - which can cause problems now and again.

```bash
function cdune() {
  if [ $# -lt 2 ]
  then
    echo 'Please provide a version and subversion number'
    echo 'The command should be of the form:'
    echo 'dune version subversion'
    echo 'Acceptable inputs could be:'
    echo 'dune 8 07'
    echo 'dune 10 02'
    echo 'dune 7 17'
    echo 'dune 8 05_01'
    exit
  fi

  if [ ${#1} -gt 1 ]
  then
    version=$1
  else
    version=0$1
  fi

  if [ ${#2} -gt 2 ]
  then
    subVersion=$2
  else
    subVersion=${2}_00
  fi

  compiler=17
  create=1

  mkdir /dune/app/users/<USER>/DUNE_v${version}_${subVersion}
  cd /dune/app/users/<USER>/DUNE_v${version}_${subVersion}
  wd=/dune/app/users/<USER>/DUNE_v${version}_${subVersion}
  source /dune/app/users/<USER>/bashScripts/setup_and_create.sh $version $subVersion $compiler $create;
}
```
**NOTE:** The versions of dunetpc following v08_39_00 will now use the qualifier `e19` and **NOT** `e17`. So you'll need to change `compiler` to `19` or `17` depending on which version of dunetpc you are building. The reason this isn't an argument to the function is because it only changes every 2-3 years.

In the above function you'll notice there is the line `source /dune/app/users/<USER>/bashScripts/setup_and_create.sh $version $subVersion;` - this is because of shells and subshells and things like that (I think). This file is actually what does the setting up. If you put what's in this file in the function above, then you won't have the correct environment set up - i.e. commands like `lar` won't work. So to get around this I have the file, written out below, stored in a directory called `bashScripts`, and just source it. 

**NOTE:** The `setup_and_create.sh` file must **_not_** be executable - otherwise it's shells and subshells problems 
again. 

If you know how to properly include the code from `setup_and_create.sh` into the function above, and have the environment set up correctly, then let me know!
```bash
#setup_and_create.sh
#!/bin/bash

source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh
setup dunetpc v${1}_${2} -q e${3}:prof

if [ ${4} -eq 1 ]
then
  mrb newDev
  source ${wd}/localProducts_larsoft_v${1}_${2}_e${3}_prof/setup
  setup larbatch
else
  source ${wd}/localProducts_larsoft_v${1}_${2}_e${3}_prof/setup
  setup larbatch
  merbsetenv
fi
``` 

## Setting up a DUNE area
The function for this is basically identical to the one above, except it doesn't create the area you specify. 

The reason why I have two functions is simply because I find it faster to type `dune 8 36` rather than having another argument and making the command `dune 0 8 36` - where the `0` might tell the function to not create the work area and to only set it up. 

If you would prefer having one function and for creating and subsequently setting areas up, then feel free to through in an `if` statement!

```bash
function dune()  {
  if [ $# -lt 2 ]
  then
    echo 'Please provide a version and subversion number'
    echo 'The command should be of the form:'
    echo 'dune version subversion'
    echo 'Acceptable inputs could be:'
    echo 'dune 8 07'
    echo 'dune 10 02'
    echo 'dune 7 17'
    echo 'dune 8 05_01'
  fi

  if [ ${#1} -gt 1 ]
  then
    version=$1
  else
    version=0$1
  fi

  if [ ${#2} -gt 2 ]
  then
    subVersion=$2
  else
    subVersion=${2}_00
  fi

  compiler=17
  create=0

  cd /dune/app/users/<USER>/DUNE_v${version}_${subVersion}
  wd=/dune/app/users/<USER>/DUNE_v${version}_${subVersion}
  source /dune/app/users/<USER>/bashScripts/setup_and_create.sh $version $subVersion $compiler $create;
}
```

## Using the Functions
To use the functions simply type something along the lines
```
[dunegpvm14] ~
$ cdune 8 36
```
to create a work area, and
```
[dunegpvm14] ~
$ dune 8 36
```
to setup an already existing area.

You might have also noticed that the functions create a bash variable `wd`. I like to have a bash alias of `alias wd='cd $wd'` in my `~/.profile_aliases` as well, so it's easy to flip back to my working area.

***

If you have any problems with the functions, let me know!

James