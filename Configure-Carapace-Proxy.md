# Carapace Configurations
Carapace configuration consists of _standard java .properties files_, containing a set of key-value pairs following the syntax `entityname.index.propertyname=value`.<br>
For each property, the `index`defines, for same `entity`, the application priority during configuration loading.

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

## Listeners
`listener.1.defaultcertificate=*`<br>
`listener.1.host=0.0.0.0`address where to listen at<br>
`listener.1.port=8080`<br>
`listener.1.enabled=true|false`<br>
`listener.1.ocsp=true|false`<br>
`listener.1.ssl=true|false`<br>
`listener.1.sslprotocols=TLSv1,TLSv1.1,TLSv1.2,TLSv1.3`<br>
`listener.1.defaultcertificate=certificate-1` id of the certificate to use as default whether none certificate has been setup<br>

## Backends
`backend.1.id=backend-1` unique id for the backend<br>
`backend.1.enabled=true|false`<br>
`backend.1.host=hostname`<br>
`backend.1.port=port`<br>
`backend.1.probePath=/tomcatstatus/up` path where the proxy looks up to check the backend reachability<br>

## Directors
`director.1.id=director-1` unique id for the director<br>
`director.1.enabled=true|false`<br>
`director.1.backends=backend-1,backend-2,...,backend-n` set of comma separated backends id<br>

## Actions
`action.1.id=action-1` unique id for the action<br>
`action.1.enabled=true|false`<br>
`action.1.type=cache` type of the action (for all the available action types see [here](https://github.com/diennea/carapaceproxy/wiki/Main-Contents-and-Concepts-of-Carapace-Proxy#Actions))<br>
`action.1.headers=header-1,header-2,...header-n` set of comma separated headers id (for more details see [HTTP Headers Management](https://github.com/diennea/carapaceproxy/wiki/HTTP-Headers-Management))

In addition to this basic properties, depending on the type of the action there are other properties to setup.
### Action Static
`action.1.file=file path-to-file` path to the file to serve as static resource

### Action Proxy and Cache
`action.1.director=director-1` id of the director to use

### Action Redirect
`action.1.code=307` HTTPS code to use in the redirect response<br>

To perform *absolute* redirects:<br>
`action.1.redirect.location=http://localhost:8080/index0.html`

To perform *relative* redirects:<br>
`action.1.redirect.proto=http|https`<br>
`action.1.redirect.host=192.0.0.1`<br>
`action.4.redirect.port=1234`<br>
`action.1.redirect.path=/index.html`<br>

## Routes
`route.1.id=route-1` unique id for the route<br>
`route.1.enabled=true|false`<br>
`route.1.action=action-1` id of the _Action_ to perform<br>
`route.1.match= ~ ".*test.*"` _RegEx_ used for the request mapping (whether not specified the route will be match to every request. For a deeply understending of **matchers** see [Matching Expression Language](https://github.com/diennea/carapaceproxy/wiki/Matching-Expression-Language) section)

## Static Certificates (stored as a file)
`certificate.1.hostname=domain` domain/id of the certificate<br>
`certificate.1.file=conf/localhost.p12` path to certificate file<br>
`certificate.1.password=testproxy` password of the PKCS12 keystore

## Manual Certificates (stored into db)
`certificate.1.hostname=domain` domain/id of the certificate<br>
`certificate.1.mode=manual`<br>

**Important:** this is just the configuration for the certificate: the content has to be uploaded via the [Carapace REST API](https://github.com/diennea/carapaceproxy/wiki/Carapace-API).

## _Acme Certificates_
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
`certificate.i.mode=acme`
<br>

## Connections management
One of the most important properties you may need to set up whether you want to drive a great amount of connections to the backends is __maxconnectionsperendpoint__. By default the value is __10__ and whether you want to change it you need to define it as follow:
`connectionsmanager.maxconnectionsperendpoint=100`

## Backend health management
_BackendHealthManager_ takes care of monitoring backend status periodically by fetching a _probe_ from the path specified in each backend with property the `probePath`. By default the value is __0__ and whether you want to change it you need to define it as follow:
`healthmanager.period=value_in_seconds`

## Cache management
`cache.maxsize=0` Maximum cache size in bytes (0 for unlimited) 
<br>
`cache.maxfile=xx` Maximum file size in bytes that carapace must cache. If not set, files of any size are cached. 
<br>