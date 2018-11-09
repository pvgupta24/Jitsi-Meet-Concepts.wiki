## Tools for analyzing the time taken by the different stages during initialization

* We measured most of the connection events and triggers using the javascript clock (_window.performance.now()_) and the _network_ tab in the browser developer tools which gives the relative time of trigger if the particular event with respect to the time of launching the application.
* First time included estimating the time taken by different stages based on _(TIME)_ tagged logs of the different triggers in the conference.

## Understanding the codebase and the general flow

Jitsi-Meet involves many layers (but that also makes it interesting).
![Layers and Components in a Jitsi Video Conference](http://static1.tothenew.com/blog/wp-content/uploads/2016/05/jitsi_blog.png)

The main components and stages involved are:
### HTML, Configurations and Application Bundling
This includes loading of following files
* index.html
* config.js
* bundle files

### XMPP Connection for sending stanzas
This involves three main concepts:
* BOSH
* XMPP login
* XMPP MUC - in jitsi-meet each conference has its own MUC

### WebRTC
This involves understanding many networking concepts like signalling protocol(XMPP), NAT, ICE, STUN, TURN.  
WebRTC consists of these five stages:
* Connect users - using a common url token
* Start signals - using a signalling protocol like XMPP
* Find candidates - finding devices behind NAT using ICE(STUN/TURN) 
* Negotiate media sessions - agree on the type of media to be communicated
* Start WebRTC - start real time communication
