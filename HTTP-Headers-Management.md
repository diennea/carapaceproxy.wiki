# Managing HTTP Headers
Carapace allows you to customize requests (from clients to Carapace, before server forwarding) and responses (from backends to Carapace, before client forwarding) by adding, removing or setting HTTP Headers.

## HTTP Response Headers
In Carapacee configuration you can specify which headers to manage as follow:

`header.i.id = HEADER_ID` id to reference in configuration<br>
`header.i.name = HEADER_NAME` standard header name<br>
`header.i.value = HEADER_VALUE` value of the header<br>
`header.i.mode = set|add|remove` to override (set), append (add) the header value or remove it
````




## HTTP Request Headers