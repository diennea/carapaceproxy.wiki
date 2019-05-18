# Intro
This is a simple draft about main contents and concepts of Carapace Proxy, what it does and how.

# Components
## Listeners
Listeners are the _entrypoints_ of the reverse proxy for incoming connections.
You need to configure them by specifying the host and port where to listen for.

## Routes
Routes are the way you tell the proxy what to do when an incoming connection (at a Listener) is established.
Each route features a *match* property for mapping incoming http requests to the proper _action_ we want to be perform, according to a set of rules (_matching conditions_) we define over some properties of the Request.

For more details about composing _matching conditions_ see [Matching Expression Language](https://github.com/diennea/carapaceproxy/wiki/Matching-Expression-Language).

## Actions
Up to now 5 different types of Actions exist:
* **static**: used to serve a static resource (file);
* **acme-challenge**: a "kind of" static action but used to serve the _acme challenge token_ used by the _Let's Encrypt_ service in order to perform required HTTP challenges in dynamic certificates issuing;
* **proxy**: used to redirect the incoming connection to the first available _backend_ from those specified by the action _director_;
* **cache**: like _proxy_ action but with "cache resources" management. Up to now cached resources are images (_png, gif, jpg, jpeg_), scripts (_js_), stylesheets (_css_) and fonts (_woff2_).
* **redirect**: used to perferom an HTTP Redirect for the incoming connection to a specified _host_ and/or _port_ and/or _uri_. By this kind of action you can also force _non secure_ connections redirection to _secure_ ones.

By default, whether you do not want/need to define your own _actions_, Carapace provides a basic set of most commonly used:
* **proxy-all**: type _proxy_ and _default director_ (*);
* **cache-if-possible**: type _cache_ and _default director_ (*);
* **not-found**: type _static_, and _default not-found_ page;
* **internal-error**: type _static_, and _default internal-error_ page;
* **acme-challenge**: type _acme-challenge_.

## Directors
Used in actions of type _proxy_ and _cache_, directors define to which backends (by common separated _ids_) perform connection proxing.

## Backends
Are the services that you want to expose to the internet and to hide behind the proxy. All you need to define is the _id_, _hostname_, _port_ and whether it's enable.