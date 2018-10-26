# XMPP
XMPP stands for **eXtensible Message and Presence Protocol**. XMPP is a popular protocol used in real-time applications for messaging, voice call and video conferencing. As the name suggests, XMPP is *extensible*, meaning that it is open to improvements and modifications. 

XMPP uses **XML**(eXtensible Markup Language) to communicate information over the network in real time.

### XMPP Architecture

XMPP has a client-server architecture. This means that all client connections pass through the server and no client is directly connected to another client. Most of the complex operations are performed on the server-side, making it easy to build client-side applications. 

### XMPP Addressing

XMPP needs a way to address nodes in a network. The format of an XMPP address is *username@server.com*, where *username* is the username of the node and *server.com* is the domain name. This address is called **Jabber ID** or **JID**, in short. A user may connect to the same account using different devices. To distinguish between such connections, a *resource* field is added. A JID of form *username@server.com* is called **bare JID**, while those of form *username@server.com/resource* are called **full JID**.

### Client-Server XML Streams

XMPP allows real-time transmissions of XML data chunks. To set up a connection with an XMPP server, the client opens a TCP connection and negotiates an XML stream with the server. When the server accepts, it also opens an XML stream with the client. XML streams help in the transmission of dynamic data in XML format, which changes asynchronously over time as new data becomes available. When the client successfully connects to the server, two XML streams are opened - one from client to server and other from server to client.