## Intro
This is a simple draft about main concepts and contents of Carapace proxy, what it does and how.

## Components
### 1. Listeners
Listeners are the _entrypoints_ of the reverse proxy for incoming connections.
You need to configure them by specifying the host and port where to listen for.

### 2. Routes
Are the way you tell the proxy what to do when an incoming connection (at a Listener) is established.
Each route defines an _url-pattern_ used to match the incoming http request and an _action_ that has to be perform in response to the request.

### 3. Actions
Up to now 4 different types of Actions may be specified:
* **static**: used to serve a static resource (file)
* **acme-challenge**: a "kind of" static action but used to serve the _acme challenge token_ used by the _Let's Encrypt_ service in order to perform required HTTP challenges in dynamic certificates issuing
* **proxy**: used to redirect the incoming connection to the first available _backend_ from those specified by the action _director_
* **cache**:

Default actions managed by de proxy:
* "proxy-all"
* "cache-if-possible"
* "not-found"
* "internal-error"
* "acme-challenge"

### 4. Directors

### 5. Backends

