# Carapace Configurations
Carapace configuration consists of _standard java .properties files_, containing a set of key-value pairs following the syntax `entityname.index.propertyname=value`. For each property, the `index`defines, for same `entity`, the application priority during configuration loading.

The Carapace Proxy configuration can be performed in actually two ways:
* Before starting the service, by a _static configuration file_ that Carapace automatically loads.
* With server up, applying a new configuration (named _dynamic_) with the REST API exposed or by editing the current one in the _Admin UI > Configuration_.

## Static configuration
The static configuration is applied only once, when the server starts. The configuration file has to be located in the _configuration folder_ of the server (_carapace-server/conf_) named _server.properties_.
For an example of static-configuration file see [server.properties](https://github.com/diennea/carapaceproxy/blob/master/carapace-server/src/main/resources/conf/server.properties).

## Dynamic configuration
The configuration is named _dynamic_ whenever the server is running and you submit a new configuration (by the REST API exposed, performing a POST request to _api/config/apply_ with the configuration you want to apply) or edit the current one by the _Admin UI > Configuration_.
For an example of dynamic-configuration file see [server.dynamic.properties](https://github.com/diennea/carapaceproxy/blob/master/carapace-server/src/main/resources/conf/server.dynamic.properties).

# Dynamic Configuration in Depth
Follow all things you can customize at runtime in the dynamic configuration.

## Backends
`backend.1.id=unique_id_for_the_backend`<br>
`backend.1.enabled=true|false`<br>
`backend.1.host=hostname`<br>
`backend.1.port=port`<br>
`backend.1.probePath=/tomcatstatus/up`    path where the proxy looks up to check the backend reachability<br>

## _Dynamic Certificates_
Carapace Proxy features an [ACME](https://en.wikipedia.org/wiki/Automated_Certificate_Management_Environment) client that allows you to __automatically__ manage _dynamic certificates_ for configured backends, by a manager that takes care of performing all necessary steps needed to issue and renew all certificates from the [Let's Encrypt](https://letsencrypt.org/) CA.
<br>

__Important:__ before go ahead and configure Carapace to manage dynamic certificates, we suggest you to read [Let's Encrypt Rate Limits Policy](https://letsencrypt.org/docs/rate-limits/).
<br>

### Enabling Carapace to manage Dynamic Certificates
By default dynamic certificates management is disabled. To enable it, you need to set an execution period > 0 for the _Dynamic Certificates Manager_ as follow:
<br>
`dynamiccertificatesmanager.period=30`    in seconds<br>

Once enabled, you can specify the size (bytes) of the Key Pairs (Public + Private keys) generated to perform certificate signing for a specific domain (default value is 2048):
<br>
`dynamiccertificatesmanager.keypairssize=1024`    size in bytes<br>

Finally, all you need to do is setup the hostnames for those you want manage a dynamic certificate:
<br>
`certificate.i.hostname=backend_domain`
<br>
`certificate.i.dynamic=true`    default false
<br>

## Connections management
One of the most important properties you may need to set up whether you want to drive a great amount of connections to the backends is __maxconnectionsperendpoint__. By default the value is __10__ and whether you want to change it you need to define it as follow:
`connectionsmanager.maxconnectionsperendpoint=100`