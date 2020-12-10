# Architecture of the library

The purpose of this page is to present briefly the global architecture of the c-axon library. This can be useful to understand the implementation, use it to port the library to another language...

## Architecture

The following schema illustrates how the library is implemented.

![Architecture](https://github.com/joelguittet/c-axon/wiki/architecture/architecture.png)

The `[ xxx ]` annotations mean the link is performed for the selected axon configuration only: PUB for publisher, SUB for subscriber, PUSH for pusher, PULL for puller, REQ for requester and REP for replier.

### axon

The `axon` part contains the exposed functions of the API to bin/connect/send/receive data. The purpose of this layer is to format messages to and from the other axon instances.

### sock

The `sock` layer perform socket creation, binding, connection, accept, send and receive operations.

It is mainly build using some threads:
- A "listener" thread for each port bound (server configuration);
- A "reader" thread for each connected port (client configuration);
- A "messenger" thread created for each message received. The thread terminates itself after the treatment of the message;
- A "sender"  thread created for each message to send. The thread terminates itself after the treatment of the message.

REP (replier) and REQ (requester) configuration have a specific treatment of the received messages:
- replier expects a reply to the message from the end user application using `axon_reply` function. the reply is sent by the messenger thread;
- requester queues each received message to a message queue created by the `axon_send` function. The queue has a unique id. It is destroyed after reception of the response or if the timeout is reached.