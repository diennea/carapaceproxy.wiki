# Expression Language for Matching Conditions
In Carapace configuration, properties like **route** and **filter** features a field **match** for defining whether to apply what defined. The way you can define whether to apply a route or a filter is by an **integrated expression language** built just to define **matching conditions** about incoming request properties like **uri**, **headers**, **method** etc. In this section will be exposed the *Matching Expression Language* to be used within **matchers**, a bounch of request properties that can be managed with it toghether with some examples.

## HTTP Request properties managed
### HTTP URI
`request.uri ~ ".*\.css"` <br>
`request.uri = "/index.html"`

### HTTP Method
`request.method = POST`<br>
`request.method = GET`<br>
`etc`

### Secure Channel (HTTPS)
`secure`<br>
`not secure`

### Content Type
`request.content-type ~ "text/.*"`<br>

### HTTP Headers
`request.headers.cookie ~ ".*userid.*"`<br>
`not request.headers.user-agent = "explorer"`<br>

Examples:
request.method = 'POST' and headers.cookie ~ /.foo./
headers.content-type = 'text/plain'
request.uri ~ /.foo./ and (not https)
listener.address = '1.2.3.4'

This language will be used for 'routes' but also to enable other fetaures, like 'filters'
filter.1.id=myfilter
filter.1.type=x-forwarder-for
filter.1.match=listener.address = '1.2.3.4'
(handle 'x-forwarder-for header' only for requests coming from listener with address '1.2.3.4' )