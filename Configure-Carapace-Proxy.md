# Intro
The Carapace Proxy configuration can be performed in actually two ways:
* Before starting the service, by a _static configuration file_ that Carapace automatically loads.
* With server up, applying a new configuration (named _dynamic_) with the REST API exposed or by editing the current one in the _Admin UI > Configuration_.

## Static configuration
The static configuration is applied only once, when the server starts. The configuration file has to be located in the _configuration folder_ of the server (_carapace-server/conf_) named _server.properties_.
For an example of static-configuration file see [server.properties](https://github.com/diennea/carapaceproxy/blob/master/carapace-server/src/main/resources/conf/server.properties).

## Dynamic configuration
The configuration is named _dynamic_ whenever the server is running and you submit a new configuration (by the REST API exposed, performing a POST request to _api/config/apply_ with the configuration you want to apply) or edit the current one by the _Admin UI > Configuration_.
For an example of dynamic-configuration file see [server.dynamic.properties](https://github.com/diennea/carapaceproxy/blob/master/carapace-server/src/main/resources/conf/server.dynamic.properties).

# Static Configuration
This section contains all things you can customize in the static configuration.
## TODO: list of what has to be configured in static config
# Dynamic Configuration
This section contains all things you can customize in the dynamic configuration.
## Configure a Backend mapping
To proxy a defined _Listener_ to a specified _Backend_ you need to setup the configuration as follow:
1. Add the [Backend](https://github.com/diennea/carapaceproxy/wiki/Main-Contents-and-Concepts-of-Carapace-Proxy#backends).
2. Add a [Director](https://github.com/diennea/carapaceproxy/wiki/Main-Contents-and-Concepts-of-Carapace-Proxy#directors) that points to the backend.
3. Add an [Action](https://github.com/diennea/carapaceproxy/wiki/Main-Contents-and-Concepts-of-Carapace-Proxy#actions) of type _proxy_ or _cache_, depending on whether you want to cache static resources or not, and pointing to the director created above.
4. Add a [Route](https://github.com/diennea/carapaceproxy/wiki/Main-Contents-and-Concepts-of-Carapace-Proxy#routes) to map each request that matches the _matching condition_ specified to the defined action.

### 1. Backend setup
`backend.1.id=localhost:8086`    id to use in the _Director_ definition<br>
`backend.1.enabled=true`<br>
`backend.1.host=localhost`<br>
`backend.1.port=8086`<br>
`backend.1.probePath=/tomcatstatus/up`    path where the proxy looks up to check the backend reachability<br>

### 2. Director setup
`director.1.id=director1`    id to use in the _Action_ definition<br>
`director.1.backends=localhost:8086`    set of __comma-separated__ backends ids to direct to <br>
`director.1.enabled=true`<br>

### 3. Action setup
`action.1.id=action1`    id to use in the _Route_ definition<br>
`action.1.type=cache`    type of the action (for all the available action types see [here](https://github.com/diennea/carapaceproxy/wiki/Main-Contents-and-Concepts-of-Carapace-Proxy#Actions))<br>
`action.1.director=director1`    id of the director to use<br>
`action.1.enabled=true`<br>

### 4. Route setup
`route.1.id=route1`<br>
`route.1.enabled=true`<br>
`route.1.action=action1`    id of the _Action_ to perform<br>
`route.1.match= ~ ".*test.*"`    _RegEx_ used for the request mapping (whether not specified the route will be match to every request. For a deeply understending of **matchers** see [Matching Expression Language](https://github.com/diennea/carapaceproxy/wiki/Matching-Expression-Language) section)
<br>

## Configure a Backend mapping

## Configure a _Dynamic Certificate_ for a Backend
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

## Configure connections management
One of the most important properties you may need to set up whether you want to drive a great amount of connections to the backends is __maxconnectionsperendpoint__. By default the value is __10__ and whether you want to change it you need to define it as follow:
`connectionsmanager.maxconnectionsperendpoint=100`