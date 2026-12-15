# Transport-Layer Security

## Table of Contents

- [Web Security](#web-security)
- [Web Security Threats](#web-security-threats)
- [Transport Layer Security (TLS)](#transport-layer-security-tls)
  - [TLS Architecture](#tls-architecture)
    - [Main components](#main-components)
    - [TLS Record Protocol](#tls-record-protocol)
    - [Change Cipher Spec (CCS) Protocol](#change-cipher-spec-ccs-protocol)
    - [Alert Protocol](#alert-protocol)
    - [Handshake Protocol](#handshake-protocol)
      - [Handshake Phases](#handshake-phases)
    - [Heartbeat Protocol](#heartbeat-protocol)

## Web Security

Web security means protecting communication between users and websites from attackers.

## Web Security Threats

![web security threats](/images/tls/websecurity-threats.png)

## Transport Layer Security (TLS)

It is a security protocol that protects data traveling between two computers over a network.

TLS evolved from an older protocol called **SSL (Secure Sockets Layer)**.

### TLS Architecture

TLS works between the application layer and the transport layer.

![tls architecture](/images/tls/tls-architecture.png)

HTTP → TLS → TCP → IP

#### Main components

1. **Record Protocol**: Protects transmitted application data
2. **Handshake Protocol**: Negotiates security parameters and keys
3. **Change Cipher Spec**: Signals a cipher-state transition in older TLS versions
4. **Alert Protocol**: Communicates errors and connection closure
5. **Heartbeat Protocol**: Checks whether the other endpoint is responsive

- **client**: The endpoint initiating the TLS connection.
- **connection**: A transport-layer connection between two endpoints.
- **endpoint**: Either the client or server of the connection.
- **handshake**: An initial negotiation between client and server that
  establishes the parameters of their subsequent interactions
  within TLS.
- **peer**: An endpoint. When discussing a particular endpoint, "peer"
  refers to the endpoint that is not the primary subject of
  discussion.
- **receiver**: An endpoint that is receiving records.
- **sender**: An endpoint that is transmitting records.
- **server**: The endpoint that did not initiate the TLS connection.

**Session**: an association between a client and a server. Sessions are created by the Handshake Protocol. Sessions define a set of cryptographic security parameters.

To help mitigate some of extra latency and computational costs of the full TLS handshake, TLS **Session Resumption** provides a mechanism to resume or share the same negotiated secret key data between multiple connections.

**Session state** defined by:

- Session identifier (arbitrary byte sequence chosen by the server)
- Peer certificate (X.509 certificate of the peer)
- Cipher spec (data encryption algorithm and more)
- Master secret (48-byte secret between client and server)

#### TLS Record Protocol

![tls record protocol](/images/tls/tls-record-protocol.png)

It takes an application message to be transmitted, fragments the data into manageable blocks, optionally compresses the data, applies a MAC, encrypts, adds a header, and transmits the resulting unit in a TCP segment.

Provides two services for TLS connections:

- **Confidentiality**: The Handshake Protocol defines a shared secret key (MAC secret) that is used for conventional encryption of TLS payloads.
- **Message Integrity**: The Handshake Protocol also defines a shared secret key that is used to form a message authentication code (MAC).

> **TLS** makes use of the **HMAC** algorithm.

#### Change Cipher Spec (CCS) Protocol

This protocol consists of a single message, which consists of a single byte with the value 1.

The CCS message **tells the peer that the sender wants to change to a new set of keys**, which are then created from information exchanged by the _Handshake Protocol_.

#### Alert Protocol

Used to convey TLS-related alerts to the peer entity. Each message in this protocol consists of two bytes.

The first byte takes the value **warning (1)** or **fatal (2)** to convey the severity of the message. If the level is fatal, TLS immediately terminates the connection.

The second byte contains **a code that indicates the specific alert**. such as unexpected_message, bad_record_mac, decompression_failure, and handshake_failure etc.

#### Handshake Protocol

The most complex part of TLS is the Handshake Protocol.

This protocol allows the server and client to authenticate each other and to negotiate an encryption and MAC algorithm and cryptographic keys to be used to protect data sent in a TLS record.

The **Handshake Protocol** is used before any application data is transmitted.

##### Handshake Phases

![handshake protocol phases](/images/tls/handshake-phases.png)

1. Establish Security Capabilities
2. Server authentication and key exchange
3. Client authentication and key exchange
4. Finish

#### Heartbeat Protocol

It is used to monitor the availability of a protocol entity.

The Heartbeat protocol runs on top of the TLS Record Protocol and consists of two message types: **heartbeat_request** and **heartbeat_response**.

&rarr; A heartbeat_request message can be sent at any time. Whenever a request message is received, it should be answered promptly with a corresponding heartbeat_response message.

**[&larr; Goto Home](../README.md)**
