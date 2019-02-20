# Intro
The Carapace Proxy configuration can be performed in actually two ways:
* Before starting, by a _static configuration file_.
* Bith server up, by a _dynamic configuration file_ or by the _Admin UI > Configuration_.

## Static configuration
The static configuration is applied only once, when the server starts. The configuration file has to be located in the _configuration folder_ of the server (_carapace-server/conf_) named _server.properties_.
For an example of static-configuration file see [server.properties](https://github.com/diennea/carapaceproxy/blob/master/carapace-server/src/main/resources/conf/server.properties).

## Dynamic configuration
The configuration is named _dynamic_ whenever the server is running and you submit a new configuration (by the REST API exposed, performing a POST request to _api/config/apply_ with the configuration you want to apply) or edit the current one by the _Admin UI > Configuration_.
For an example of dynamic-configuration file see [server.db.dynamic.properties](https://github.com/diennea/carapaceproxy/blob/master/carapace-server/src/main/resources/conf/server.db.dynamic.properties).