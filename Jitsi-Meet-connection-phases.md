## Tools for analyzing the time taken by the different stages during initialization

* We measured most of the connection events and triggers using the javascript clock (`window.performance.now()`) and the _network_ tab in the browser developer tools which gives the relative time of trigger if the particular event with respect to the time of launching the application.
* First time included estimating the time taken by different stages based on `(TIME)` tagged logs of the different triggers in the conference.

## Understanding the codebase and the general flow

Jitsi-Meet involves many layers (but that also makes it interesting).
![Layers and Components in a Jitsi Video Conference](http://static1.tothenew.com/blog/wp-content/uploads/2016/05/jitsi_blog.png)

The main components and stages involved along with the time measurements (in ms) are:
### HTML, Configurations and Application Bundling
This includes loading of following files
* index.html
* config.js
* bundle files

> (TIME) index.html loaded:	 614.6999999982654

The time taken for the `index.html` to load on the browser.

> (TIME) Sending external connect XHR:	 619.299999998475

The time at which the `AJAX request` is sent to the webservice for creating the `BOSH sessions` on the server machine where the XMPP server is also deployed. This provides for a faster way for creating a BOSH session and attaching the client with the connection which was opened on the server and whose configuration (jid, rid, sid and password) was attached with the Strophe.

> [react/index.web.js] <HTMLDocument.<anonymous>>:  (TIME) document ready:	 1213.8000000013562
DOM elements are loaded and other modules (react etc.) can be injected wherever required
> (TIME) external connect XHR done:	 1302.9999999998836

### XMPP Connection for sending stanzas
This involves three main concepts:
* BOSH
* XMPP login
* XMPP MUC - in jitsi-meet each conference has its own MUC

> [modules/xmpp/xmpp.js] <t.value>:  (TIME) Strophe Attaching	:1412.5999999996566

> [modules/xmpp/xmpp.js] <t.value>:  (TIME) Strophe attached:	 1413.7999999984459

> [modules/connectivity/ParticipantConnectionStatus.js] <new e>:  RtcMuteTimeout set to: 2000

> [modules/xmpp/ChatRoom.js] <t.value>:  (TIME) MUC joined:	 2626.0000000002037

### WebRTC
This involves understanding many networking concepts like signalling protocol(XMPP), NAT, ICE, STUN, TURN.  
WebRTC consists of these five stages:
* Connect users - using a common url token
* Start signals - using a signalling protocol like XMPP
* Find candidates - finding devices behind NAT using ICE(STUN/TURN) 
* Negotiate media sessions - agree on the type of media to be communicated
* Start WebRTC - start real time communication
