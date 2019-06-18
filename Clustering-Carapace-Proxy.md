# Clustering

Carapace features the possibility to be used in cluster mode, with multiple replicated-instances of the service (one for each peer of the cluster), coordinated by Zookeeper Service.

## Cluster configuration
First of all, configure the file **server.properties** as this sample [cluster.properties](https://github.com/diennea/carapaceproxy/blob/master/carapace-server/src/main/resources/conf/cluster.properties) in order to use tell the service to run as a single peer of a cluster.

Most important properties to configure are:
* a unique **peer.id**
* the list of **zkAddress**, for ZooKeeper Service connection
* the Bookkeeper properties used by the HerdDB database

**NB:** Whether you want to setup a cluster on a single machine, you need to set different port numbers for every instance of Carapace Admin, embedded HerdDB, and an offset for proxy Listeners:
`listeners.offset.port=10`

## Carapace Cluster Setup & Startup
Once configured the **server.properties** file, the service has to be replicated in each machine you want to be a peer of the cluster just by copy-pasting the service directory.

Once done, you just need to launch the Zookeeper service by running, on a single peer (this just for a "single-machine-cluster", for a multi-machine-cluster you need to start a standalone Zookkeeper Service):

`service zookeeper start`

and then, for each Caracace instance you've installed:

`service server start`
