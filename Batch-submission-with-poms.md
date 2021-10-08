# Under construction

There are three key components to running a POMS campaign:

1. Specifying a POMS configuration
2. Setting up a POMS campaign
3. Providing an authentication proxy

We'll go through each in turn, but will note now that authentication proxies periodically expire, so while any given configuration and campaign should remain stable over time, new proxies will need to be provided periodically.

## POMS configuration file
Any POMS campaign runs based on the default settings provided in a configuration file which you'll maintain on FNAL systems, most likely somewhere in /dune/app/users/<username>. For the purpose of this guide, there is an example configuration file: [dunefd_hd_reco.cfg](https://github.com/imawby/Warwick-Group/blob/master/dunefd_hd_reco.cfg), which will be used to give an overview of settings, and the things you'll want to change in your own configuration file. Various settings can be overridden when defining the campaign in step 2.