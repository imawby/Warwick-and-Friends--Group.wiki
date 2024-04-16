Metacat (in combination with rucio) is the replacement for samweb moving forward. It allows you to query and modify datasets.

# Getting set up for Metacat

There are a number of steps needed to get started with Metacat, hopefully this will be streamlined in the future, but for now, you should do the following:

1. kx509 and voms-proxy

This is the usual stuff you have to do to access DUNE data, uses POMS etc, but for completeness the steps are included here - it is strongly recommended that you add these steps to a script you can run each time you login. This assumes you've already run kinit itself.

```
kx509
voms-proxy-init -noregen -rfc -voms dune:/dune/Role=Analysis -valid 120:00
source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh
source /cvmfs/fermilab.opensciencegrid.org/products/common/etc/setups.sh
setup fife_utils
upload_file --experiment dune --vaulttoken
upload_file --experiment dune --proxy
```

2. Metacat environment variables

Metacat needs to know the locations of a bunch of files, servers, etc. Here are the environment variables you should set for this purpose. Note, you need to know your voms proxy location for this, you can get this via

`voms-proxy-info -all`

within the printout, you'll find a path to a file, something like `/tmp/x509up_u56471`, this is what you will want - I'll use this path in the examples below, but obviously your user ID will be different.

```
export X509_USER_PROXY=/tmp/x509up_u56471
export X509_USER_KEY=/tmp/x509up_u56471
export DATA_DISPATCHER_URL=https://metacat.fnal.gov:9443/dune/dd/data
export DATA_DISPATCHER_AUTH_URL=https://metacat.fnal.gov:8143/auth/dune
export METACAT_AUTH_SERVER_URL=https://metacat.fnal.gov:8143/auth/dune
export METACAT_SERVER_URL=https://metacat.fnal.gov:9443/dune_meta_demo/app
export PATH=${HOME}/.local/bin:$PATH
```

3./ Metacat authentication

Assuming all of the above steps have been undertaken correctly, the next step is
```
metacat auth mydn
```

This should return a string output like

```
CN=2074508714,CN=UID:chappell,CN=Andrew Chappell,OU=People,O=Fermi National Accelerator Laboratory,C=US,DC=cilogon,DC=org
```

You need to copy this string, and add it to the [Metacat Database](https://metacat.fnal.gov:9443/dune_meta_prod/app/gui/users). Find your FNAL username in this list and click it. You 'll see `X.509 DNs` on the page. Paste your DN into the text box, click `Add` and then click `Save`.

4. Metacat login

To login to Metacat (hopefully you shouldn't need the auth step again), you can run:

```
metacat auth login -m x509 <username>
```

You should now be able to issue Metacat queries (including dataset creation etc).