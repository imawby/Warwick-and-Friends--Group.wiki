# hadd within /pnfs

It is 'unsafe' to use hadd with /pnfs addresses and instead one should use xrootd URIs instead. Unfortunately wildcards do not work with xrootd URIs (I don't think) and so i've developed this workflow: 

```
find /pnfs/dune/persistent/users/imawby/nue_reco/cheatCharacterisation/CCNuSel_tree_highestPandrizzleScore_ana/46589896_*/ccnutree.root >> "pnfsPaths.txt"

pnfsToXRootD < pnfsPaths.txt > xrootPaths.txt

hadd /dune/app/users/imawby/cheatCharacterisationTree/ccnutree_nue.root @xrootPaths.txt
```

Some comments:
* pnfsToXRootD is a snazzy macro that converts pnfs paths to xrootd paths. For it to work you need to 'kinit' and 'kx509' and have dunetpc setup. In order to get the appropriate addresses you must to pass the global path (starting from /pnfs).
* You should direct the output to a non-pnfs area since apparently not doing this is bad