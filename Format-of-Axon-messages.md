# Format of Axon messages

Axon is based on AMP messages. The purpose of this page is to indicate the format of messages on top of AMP. A description of the fields is done.

For more information of AMP messages format you can checkout the c-amp Wiki at [Format of AMP messages](https://github.com/joelguittet/c-amp/wiki/Format-of-AMP-messages).

## Push / Pull

Push instances distribute messages to connected Pull clients/servers using a Round-Robin mechanism. Messages are sent each time to the next available socket. Push instances have also a queuing mechanism to handle loss of connections and send them upon the next connection.

Pull instances receives messages from Push servers/clients.

Both Push and Pull instances can be server (binding a socket) or client (connecting to a socket).

The format of messages transmitted by Push instances is the following.

```
+-------------+-------------+-------+-------------+
| AMP field 1 | AMP field 2 | ..... | AMP field N |
+-------------+-------------+-------+-------------+
```

## Pub / Sub

Pub instances distribute messages to all connected Sub clients/servers using a broadcast mechanism. Messages are sent each time to all available sockets. Pub instances have no queuing mechanism.

Sub instances receives messages from Pub servers/clients.

Sub instances may optionally subscribe to one or more "topics" (the first multipart value), using string patterns or regular expressions.

Both Pub and Sub instances can be server (binding a socket) or client (connecting to a socket).

The format of messages transmitted by Pub instances is the following.

```
+-------------+-------------+-------+-------------+
| AMP field 1 | AMP field 2 | ..... | AMP field N |
+-------------+-------------+-------+-------------+
```

## Req / Rep

Req instances distribute messages to connected Rep clients/servers using a Round-Robin mechanism. Messages are sent each time to the next available socket. Req instances have also a queuing mechanism to handle loss of connections and send them upon the next connection. A timeout is specified to wait the reply.

Rep instances receives messages from Req servers/clients and reply (or not).

Both Req and Rep instances can be server (binding a socket) or client (connecting to a socket).

The format of messages transmitted by Req instances is the following.

```
+-------------+-------------+-------+-------------+----------------+
| AMP field 1 | AMP field 2 | ..... | AMP field N | `pid:id` field |
+-------------+-------------+-------+-------------+----------------+
```

The `pid:id` field is a string built with the `pid` of the process and a unique integer `id` which is a simple counter starting from 0 and increment by 1 each time a message is sent.

The format of messages transmitted by Rep instances in response to the above message is the following.

```
+-------------+-------------+-------+-------------+----------------+
| AMP field 1 | AMP field 2 | ..... | AMP field M | `pid:id` field |
+-------------+-------------+-------+-------------+----------------+
```

The `pid:id` field is a copy of the `pid:id` field transmitted by the Req message. This permits to perform a verification of the sender using the `pid` and to provide the response to the right request using the `id`.
