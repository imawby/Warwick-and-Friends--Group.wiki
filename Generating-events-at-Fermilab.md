## Accessing Fermilab systems
First, you'll need to authenticate with Kerberos (note the capitalisation of FNAL.GOV is important here):
```
> kinit yourusername@FNAL.GOV
```
You can check that this works via:
```
> klist
Valid starting     Expires               Service principal
DD/MM/YY HH:MM:SS  DD/MM/YY HH:MM:SS     krbtgt/FNAL.GOV@FNAL.GOV
                renew until DD/MM/YY HH:MM:SS
```
Note that you can destroy your Kerberos keyring before the expiration time by running `kdestroy`.

To log into a dunegpvm machine (07 is an arbitrary machine number, but note lowercase `fnal.gov` here):
```
ssh -XY yourusername@dunegpvm07.fnal.gov
```
You should already have a workspace that you can use at `/dune/app/users/yourusername/`

## Potential login error messages

If you see an error along the lines of `/nashome/c/<yourusername>/.bash_profile: Permission denied` you can fix this as follows (thanks to John):

On your Warwick machine, create or update the file `~/.ssh/config` with the following lines:
```
Host *.fnal.gov
   ForwardAgent yes
   ForwardX11 yes
   ForwardX11Trusted yes
   GSSAPIAuthentication yes
   GSSAPIDelegateCredentials yes
```
## Setting up DUNE software
Source the DUNE setup script:
```
source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh
```
Get a list of all dunetpc versions:
```
ups list -aK+ dunetpc
```
Choose a version (probably the latest) and set it up:
```
setup dunetpc v08_39_00 -q e19:prof
```
## Finding .fcl files
.fcl files are located in `$DUNETPC_DIR/job` and `$LARSIM_DIR/job`. An example `.fcl` file to generate neutrino events in DUNE FD is:
```
/cvmfs/dune.opensciencegrid.org/products/dune/dunetpc/v08_39_00/job/prodgenie_nu_dune10kt.fcl
```
Follow the chain of included .fcl files, e.g.:
```
Prodgenie_common_dunefd.fcl
Genie_dune.fcl
```
Below is a small bash script to find .fcl files:
```
#!/bin/sh
echo "Have you setup dune before running this?."
echo "Searching for "$1"..."
find $DUNETPC_DIR -name $1
find $LARSIM_DIR -name $1
find $LARDATA_DIR -name $1
```
Execute this script as:
```
./pathtoscript.sh nameoffclfile.fcl
```
or alternatively, alias the script in your `~/.bashrc` file, adding the line:
```
alias findfcl=./pathtoscript.sh
```
Source the file to make the alias available immediately. Now you can run:
```
findfcl nameoffclfile.fcl
```
## Generating events with GENIE
Before you can generate events, you'll need to run kinit again, this time within your FNAL login, to get permissions to access the flux files. As before, run:
```
kinit yourusername@FNAL.GOV
klist
```
Now, to get access to the flux files you should run the additional command:
```
kx509
```
To start generating events, run:
```
lar -c prodgenie_nu_dune10kt.fcl -n 10
```
Once complete, you should have an output root file that you can `scp` to your Warwick machine for further processing. If you want to avoid typing passwords, you can execute the `scp` from Warwick (assuming your using a session in which you've run `kinit`):
```
scp yourusername@dunegpvm07.fnal.gov:/dune/app/users/yourusername/yourpath/myrootfile.root .
```