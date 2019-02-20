## Intro
This is a simple draft about main concepts and contents of Carapace proxy, what it does and how.

## Components
### 1. Listeners
Listeners are the _entrypoints_ of the reverse proxy for incoming connections.
You need to configure them by specifying the host and port where to listen for.

### 2. Routes
Are the way you tell the proxy what to do when an incoming connection (at a Listener) is established.
Each route defines an _url-pattern_ used to match the incoming http request and the _action_ to perform in response to the request.

### 3. Actions
Up to now 4 different types of Actions exist:
* **static**: used to serve a static resource (file);
* **acme-challenge**: a "kind of" static action but used to serve the _acme challenge token_ used by the _Let's Encrypt_ service in order to perform required HTTP challenges in dynamic certificates issuing;
* **proxy**: used to redirect the incoming connection to the first available _backend_ from those specified by the action _director_;
* **cache**: like _proxy_ action but with "cache resources" management. Up to now cached resources are images (_png, gif, jpg, jpeg_), scripts (_js_), stylesheets (_css_) and fonts (_woff2_).

By default, whether you do not want/need to define your own _actions_, Carapace provides a basic set of most commonly used:
* **proxy-all**: type _proxy_ and _default director_ (*);
* **cache-if-possible**: type _cache_ and _default director_ (*);
* **not-found**: type _static_, and _default not-found_ page;
* **internal-error**: type _static_, and _default internal-error_ page;
* **acme-challenge**: type _acme-challenge_.

### 4. Directors
Used in actions of type _proxy_ and _cache_, directors define which backends (by common separated _id_s) has to be proxed.

### 5. Backends


