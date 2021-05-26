## Client-Server Protocol <a href="https://www.tudelft.nl"><img align="right" width="100" src="./.img/logui.svg" /></a>

In order for the LogUI client to effectively communicate with the LogUI server, we need to have some ground rules, or a *protocol* in place. This page provides a high-level overview of the protocol in place, as well as providing an explanation of any errors you may see during the connection process.

> It should be noted that the vast majority of the protocol deals with establishing the connection at the *application level*. While the LogUI client uses WebSockets to connect to the LogUI server, we must undertake a series of steps once this initial connection is established to verify that we *should* be logging interactions from a given instance of the LogUI client.

### The Protocol &mdash; Main Steps

### Handshake Error Codes

When connecting, the LogUI client may find that the LogUI server sends back an error code, and abruptly closes the connection. In this instance, the LogUI client will raise an `Error` in the browser, reporting what the problem is. For reference, the possible error codes are listed below, with an explanation of each.

> Why do the error codes start at `400x`? Because HTTP `4xx` error codes denote bad requests. All of the errors below pertain to the client issuing a request which the server cannot respond to. When more error codes are included in the future, they'll pertain to the type of error, so a server error would start with `5xxx`.

> **You may assume that a WebSocket connection has been established between the client and the server for all of these errors to happen. These errors pertain to the *application layer*, not the network layer.**

#### Error `4000` **(Unused)**

This error code is currently unused by the LogUI server. It was used for debugging purposes.

#### Error `4001` **(Bad Message Request)**

If the LogUI client sends a message to the LogUI server that is malformed (is not valid JSON, or does not contain the expected fields), the LogUI server will respond with a `4001` error code. At this point, the underlying WebSocket connection will be closed.

For a message to be considered valid, the message **must** meet the following criteria.

- The message must be valid JSON.
- The message must have a `sender` field, with a value of `logUIClient`.
- The message must have a `type` field, with the value set to one of the following.
  - `handshake` for an initial handshake initiation message.
  - `logEvents` for the sending of events to be stored.
  - `closedown` for a message alerting the LogUI server that the client will terminate the connection.

If the LogUI client connects to the LogUI server without first initiating a handshake (i.e., it attempts to send `logEvents` straight away), the connection will be closed with error `4001`.

> `closedown` is a valid `type`, but is however not currently used. For the connection to be closed, the LogUI client at present simply needs to send a `logEvents` message with the final batch of events to log, and then simply closes the connection.

#### Error `4002` **(Bad Handshake)**



#### Error `4003` **(Unsupported LogUI Client Version)**

#### Error `4004` **(Bad Authorisation Token)**

#### Error `4005` **(Unrecognised Domain)**

#### Error `4006` **(Bad Session ID)**

#### Error `4007` **(Not Accepting New Sessions)**