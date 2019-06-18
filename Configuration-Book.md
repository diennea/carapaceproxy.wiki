# Practical Use Case Configurations
This is a sketchbook for all useful configuration you may need.

## Backend Mapping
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