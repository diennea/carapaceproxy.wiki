## Intro
This is a simple draft about main concepts and contents of Carapace proxy, what it does and how.

## Components
### 1. Listeners
Listeners are the _entrypoints_ of the reverse proxy for internet connections.
You need to configure them by specifying the url and port where to listen for connections.

### 2. Routes
Are the way you tell the proxy what to do when an incoming connection (at a Listener) is established.
Each route defines an _url-pattern_ used to match the incoming http request and the _action_ that has to be perform in response to it.

### 3. Actions
Default actions:
* "proxy-all"
* "cache-if-possible"
* "not-found"
* "internal-error"
* "acme-challenge"

### 4. Directors

### 5. Backends

