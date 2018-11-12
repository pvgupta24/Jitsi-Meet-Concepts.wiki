## Introduction
Till date, applications using the Extensible Messaging and Presence Protocol (XMPP) on the Web have made use of Bidirectional-streams Over Synchronous HTTP (BOSH), an XMPP binding to HTTP. BOSH is based on the HTTP "long polling" technique, and it suffers from high transport overhead compared to XMPP's native binding to TCP. In addition, there are a number of other [known issues with long polling](https://github.com/pvgupta24/Jitsi-Meet-Optimization/wiki/HTTP-Long-Polling#drawbacks-of-using-http-long-polling) that have an impact on BOSH-based systems. The WebSocket protocol [RFC6455] exists to solve these kinds of problems and is a bidirectional protocol that provides a simple message-based framing layer, allowing for more robust and efficient communication in web applications. <br>
The WebSocket protocol enables two-way communication between a client and a server, effectively emulating TCP at the application layer and, therefore, overcoming many of the problems with existing long-polling techniques for bidirectional HTTP.

## Handshake

   The XMPP subprotocol is used to transport XMPP over a WebSocket
   connection. 
   If a client receives a handshake response that does not include
   'xmpp' in the 'Sec-WebSocket-Protocol' header, then an XMPP
   subprotocol WebSocket connection was not established and the client
   MUST close the WebSocket connection.

   The following is an example of a WebSocket handshake, followed by
   opening an XMPP stream:
```
   C:  GET /xmpp-websocket HTTP/1.1
       Host: example.com
       Upgrade: websocket
       Connection: Upgrade
       Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
       Origin: http://example.com
       ...
       Sec-WebSocket-Protocol: xmpp
       Sec-WebSocket-Version: 13

   S:  HTTP/1.1 101 Switching Protocols
       Upgrade: websocket
       Connection: Upgrade
       ...
       Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
       Sec-WebSocket-Protocol: xmpp
```
WebSocket connection established
```
   C:  <open xmlns="urn:ietf:params:xml:ns:xmpp-framing"
             to="example.com"
             version="1.0" />

   S:  <open xmlns="urn:ietf:params:xml:ns:xmpp-framing"
             from="example.com"
             id="++TR84Sm6A3hnt3Q065SnAbbk3Y="
             xml:lang="en"
             version="1.0" />
```

## Discovering the WebSocket Connection Method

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

## Security Considerations
The WebSocket binding for XMPP differs in several respects from the TCP binding.
1. The method for discovering a connection endpoint uses Web-host Metadata files retrieved via HTTPS from a URL at the XMPP service domain.  From a security standpoint, this is functionally equivalent to resolution via DNS SRV records (and still relies on the DNS for resolution of the XMPP source domain).
2. The method for authenticating a connection endpoint uses TLS as in the TCP binding. The delegation from the XMPP service domain to the connection endpoint address (if any) is accomplished via the discovery method described previously. Thus, the connection endpoint is still authenticated, and the delegation is secure as long as the Web-host Metadata file is retrieved via HTTPS.
3. The framing method sends one top-level XML element per WebSocket message, instead of using streaming XML as in the TCP binding. However, the framing method has no impact on the security properties of an XMPP session (e.g., end-to-end encryption of XML stanzas can be accomplished just as easily with WebSocket framing as with streaming XML).
4. In all other respects, the WebSocket binding does not differ from the TCP binding and thus, does not modify the security properties of the protocol.

## References

* https://tools.ietf.org/html/rfc7395#section-3.9
