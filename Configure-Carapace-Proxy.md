# Intro
The Carapace Proxy configuration can be performed in actually two ways:
* Before starting the service, by a _static configuration file_ that Carapace automatically loads.
* With server up, applying a new configuration (named _dynamic_) with the REST API exposed or by editing the current one in the _Admin UI > Configuration_.

## Static configuration
The static configuration is applied only once, when the server starts. The configuration file has to be located in the _configuration folder_ of the server (_carapace-server/conf_) named _server.properties_.
For an example of static-configuration file see [server.properties](https://github.com/diennea/carapaceproxy/blob/master/carapace-server/src/main/resources/conf/server.properties).

## Dynamic configuration
The configuration is named _dynamic_ whenever the server is running and you submit a new configuration (by the REST API exposed, performing a POST request to _api/config/apply_ with the configuration you want to apply) or edit the current one by the _Admin UI > Configuration_.
For an example of dynamic-configuration file see [server.db.dynamic.properties](https://github.com/diennea/carapaceproxy/blob/master/carapace-server/src/main/resources/conf/server.db.dynamic.properties).

## Configure a Backend mapping
To proxy a defined _Listener_ to a specified _Backend_ you need to setup the configuration as follow:
1. Add the Backend;
2. Add a _Director_ that points to the backend;
3. Add an _Action_ of type _proxy_ or _cache_, depending on whether you want to cache static resources or not, and pointing to the director created above;
4. Add a _Route_ that maps each request that match with a specified _regexp_ to the defined action.

### 1. Backend setup