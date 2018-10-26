## Introduction
Web applications were originally developed around a client-server model, where the Web client is always the initiator of transactions, requesting data from the server. Thus, there was no mechanism for the server to independently send, or push, data to the client without the client first making a request.

### Need for HTTP Long Polling in Real Time applications
In real time applications, the client needs the most recent and updated information at all times with no delay. In HTTP Polling, the client at regular intervals makes a request to the server, asking for any updates, and the server replies instantly with updates if any. This mechanism although introduces a delay, as the client requests once in a particular time interval. Hence we need a mechanism (like HTTP Long Polling) that overcomes in this limitation.

### What is HTTP Long Polling?
To overcome the above described deficiency, in HTTP long polling, the client polls the server requesting for new information. The server holds this request open until new data is available. Once available, the server responds and sends the new information. When the client receives the new information, it immediately sends another request, and the operation is repeated. This effectively emulates a server push feature.