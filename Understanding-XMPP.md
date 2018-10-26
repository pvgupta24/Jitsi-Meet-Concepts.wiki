# XMPP
XMPP stands for **eXtensible Message and Presence Protocol**. XMPP is a popular protocol used in real-time applications for messaging, voice call and video conferencing. As the name suggests, XMPP is *extensible*, meaning that it is open to improvements and modifications. 

XMPP uses XML to communicate information over the network in real time.

### XMPP Addressing

XMPP needs a way to address nodes in a network. The format of an XMPP address is *username@server.com*, where *username* is the username of the node and *server.com* is the domain name. This address is called **Jabber ID** or **JID**, in short. A user may connect to the same account using different devices. To distinguish between such connections, a *resource* field is added. A JID of form *username@server.com* is called **bare JID**, while those of form *username@server.com/resource* are called **full JID**.