# Jitsi Meet connection phases

## Tools for analyzing the time taken by the different stages during initialization

* We measured most of the things using the javascript clock (_window.performance.now()_) and the _network_ tab in the developer tools. 
* As a first step, we opened the js console and searched for _(TIME)_ - many of the stages are measured.

## Understanding the codebase and the general flow

Jitsi-meet involves many layers (but that also makes it interesting). The main stages are:

1. **HTML part**: This includes loading of following files:  
* index.html
* config.js
* bundle files

2. **XMPP part**: This involves three main concepts:
* BOSH
* XMPP login
* XMPP MUC - in jitsi-meet each conference has its own MUC

3. **WebRTC part**: This involves understanding many networking concepts like signalling protocol(XMPP), NAT, ICE, STUN, TURN.  
WebRTC consists of these five stages:
* Connect users - using a common url token
* Start signals - using a signalling protocol like XMPP
* Find candidates - finding devices behind NAT using ICE(STUN/TURN) 
* Negotiate media sessions - agree on the type of media to be communicated
* Start WebRTC - start real time communication
