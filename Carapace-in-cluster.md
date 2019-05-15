# Clustering

Carapace features the possibility to be used in cluster mode, with multiple replicated-instances of the service (one for each peer of the cluster), coordinated by Zookeeper Service.

## Cluster configuration
First of all, configure the file **server.properties** as follow, in order to use tell the service to run as a single peer of a cluster:

