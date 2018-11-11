### Discovering the WebSocket Connection Method

The procedure used for connecting to an XMPP server in TCP binding is to discover the TCP/IP address and port of the server using Domain Name System service (DNS SRV) records. However, web browsers and other WebSocket-capable software applications typically cannot obtain such information from the DNS. An alternative way is needed for the client to discover information about the server's connection methods. The alternative lookup process uses **Web-host Metadata** [RFC6415] and **Web Linking** [RFC5988]. Conceptually, the host-meta lookup process used for the WebSocket binding is analogous to the DNS SRV lookup process used for the TCP binding.
The process is as follows.
1.  Send a request over secure HTTP to the path "/.well-known/host-meta" at an HTTP origin [RFC6454] that matches the XMPP service domain (e.g., a URL of "https://im.example.org/.well-known/host-meta" if the XMPP service domain is "im.example.org").
2.  Retrieve a host-meta document specifying a link relation type of "urn:xmpp:alt-connections:websocket", such as:

```
<XRD xmlns='http://docs.oasis-open.org/ns/xri/xrd-1.0'>
 <Link rel="urn:xmpp:alt-connections:websocket"
 href="wss://im.example.org:443/ws" />
</XRD>
```

Servers may expose discovery information using host-meta documents,and clients may use such information to determine the WebSocket endpoint for a server.

