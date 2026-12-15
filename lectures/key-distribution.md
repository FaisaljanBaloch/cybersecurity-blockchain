# Key Distribution

## Table of Contents

- [Symmetric Key Distribution Using Symmetric Encryption](#symmetric-key-distribution-using-symmetric-encryption)
  - [KDC](#kdc)
  - [Key Distribution Scenario](#key-distribution-scenario)
  - [Hierarchical Key Control](#hierarchical-key-control)
  - [Session Key Lifetime](#session-key-lifetime)
  - [Transparent Key Control](#transparent-key-control)
  - [Decentralized Key Control](#decentralized-key-control)
  - [Session Keys with Control Vector](#session-keys-with-control-vector)
    - [Encryption](#encryption)
    - [Decryption](#decryption)
    - [Advantages](#advantages)
- [Symmetric Key Distribution Using Asymmetric Encryption](#symmetric-key-distribution-using-asymmetric-encryption)
  - [Key Encapsulation Mechanism (KEM)](#key-encapsulation-mechanism-kem)
    - [Main operations](#main-operations)
    - [Usage example](#usage-example)
  - [Public Key Distribution](#public-key-distribution)
    - [Public Announcement of Public Keys](#public-announcement-of-public-keys)
    - [Publicly Available Directory](#publicly-available-directory)
    - [Public-Key Authority](#public-key-authority)
    - [Public-Key Certificates](#public-key-certificates)
- [Digital Certificates](#digital-certificates)
  - [Main applications](#main-applications)
  - [Certificate Authority (CA)](#certificate-authority-ca)
    - [Main responsibilities](#main-responsibilities)
    - [Certificate hierarchy](#certificate-hierarchy)
- [X.509 certificates](#x509-certificates)
  - [Structure of X.509](#structure-of-x509)
  - [Certificate Revocation](#certificate-revocation)
  - [Public Key Infrastructure (PKI)](#public-key-infrastructure-pki)

The process of securely sharing or establishing cryptographic keys between communicating parties so they can encrypt and decrypt messages without letting eavesdroppers get hold of the keys.

## Symmetric Key Distribution Using Symmetric Encryption

For symmetric encryption to work, the two parties must share the same key, and that key must be protected from access by others.

&rarr; If A and B each has an encrypted connection to a **third party C**, C can deliver a key on the encrypted links to A and B. Here, the **Key Distribution Center (KDC)** comes into the picture.

KDC maintains hierarchy of keys, at least two levels:

1. persistent **master key** shared by the KDC and the users
2. temporary **session key** for each pair of users

### KDC

A KDC is a trusted central server responsible for distributing secret keys.

It uses two types of keys:

1. Master Key (Km)
   - Long-term secret key.
   - Shared between a user and the KDC.
   - Used to protect session-key distribution.

2. Session Key (Ks)
   - Temporary secret key.
   - Used for communication between two users.
   - Can be replaced regularly to improve security.

### Key Distribution Scenario

Let us assume that user A wishes to establish a logical connection with B and requires a one-time session key to protect the data transmitted over the connection.

![Key distribution scenario](/images/key-distribution/kd-scenario.png)

1. A issues _a request_ to the KDC, including: **identity of A and B, and a unique identifier N1** (nonce).
2. The KDC responds with **a message encrypted using Ka**, i.e., the master key shared with A. The message includes **the session key Ks and the original request message** (to allow A for matching the response with the appropriate request). Moreover, KDC transmits **a message encrypted using Kb**, i.e. the master key shared with B. Such a message includes **the session key Ks and the identifier of A**.
3. A forwards to B the information originated at the KDC for B. Being encrypted with Kb, this information is protected from eavesdropping.

Now B knows the session key Ks and the identity of the other party. After step 3, A and B may start communicating privately, using the session key. However, two additional steps are desirable:

4. Using the session key Ks, **B sends a nonce N2 to A**.
5. Using the session key Ks, A responds with f(N2), where f() is a function that performs some transformation on N2 that is known to B (e.g., adding one)

These last steps assure B that the original message it received (step 3) was not a replay sent by an attacker that is not A and does not own Ks.

### Hierarchical Key Control

For very large networks, it may not be practical to limit the key distribution function to a single KDC.

A hierarchy of KDCs can be established:

- **local KDC**: responsible for a small domain (single LAN, or single building)
- **global KDC**: used by local KDCs when a pair of users desire a shared session key.

The hierarchical concept can be extended to three or even more layers, depending on the size of the user population and the geographic scope of the internetwork.

### Session Key Lifetime

Competing considerations:

- the more frequently the session keys are changed, the more secure they are
- session key distribution delays the start of the communication

For **connection-oriented protocols** (e.g., TCP): use the same session key for the length of time the connection is open.

> If the connection has a very long lifetime, it would be prudent to change the session key periodically.

For connectionless protocols (e.g., UDP), there is no explicit connection initiation or termination. Thus, it is not obvious how often one needs to change the session key.

> Best strategy: use a given session key for a certain fixed period only or for a certain number of transactions.

### Transparent Key Control

Transparent key control means the application does not need to manage encryption keys directly.

Instead, key management is handled by lower-level security services.

**Assumption**: connection-oriented end-to-end protocol, such as TCP.

The **security service** module behaves transparently with respect to the application. It may consist of functionality of the transport or network layer.

![transparent key control and distribution](/images/key-distribution/tkc-distribution.png)

### Decentralized Key Control

Unlike a centralized KDC system, decentralized key control allows two communicating parties to establish a session key without contacting a central server for every exchange.

![decentralized key control](/images/key-distribution/decentralized-kd.png)

1. A issues a request for a session key, including a nonce N1.
2. B responds with a message that is encrypted with the master key. The response includes the session key Ks, f(N1), and N2.
3. Using the new session key Ks, A returns f(N2) to B.

### Session Keys with Control Vector

A control vector specifies how a particular session key may be used.

It establishes restrictions on the key.

In addition to separating master keys from session keys, we may wish to **define different types of session keys** on the basis of use, such as (examples):

- Data-encrypting key, for general communication across a network
- PIN-encrypting key, for personal identification numbers (PINs) used in electronic funds transfer and point-of-sale applications
- File-encrypting key, for encrypting files stored in publicly accessible locations

![session keys vector scheme](/images/key-distribution/kd-vector-scheme.png)

_In the control vector scheme_, each session key has an associated control vector consisting of a number of fields that specify the uses and restrictions for that session key. The length of the control vector may vary.

#### Encryption

- Hash value = h = H(CV)
- Key input = Km ⊕ h
- Ciphertext = E([Km ⊕ h], Ks)

When the encrypted session key is delivered to a user from the KDC, it is **accompanied by the CV in clear form**. In this way, the recipient can compute h and proceed with the decryption of the session key.

#### Decryption

session key = D([Km ⊕ h], E([Km ⊕ h], Ks))

#### Advantages

- no restriction on length of the control vector
- the control vector is always available in clear form

## Symmetric Key Distribution Using Asymmetric Encryption

One of the most important uses of a public-key cryptosystem is to **encrypt secret keys for distribution**.

Simple scheme proposed by Merkle:

![Merkle key distribution scheme](/images/key-distribution/merkle-kd.png)

### Key Encapsulation Mechanism (KEM)

A Key Encapsulation Mechanism allows two parties to establish a shared secret using public-key cryptography.

**Example**: RSA + AES

#### Main operations

1. **Key generation**: Create public and private keys.
2. **Encapsulation**: Generate a shared secret and its encapsulated representation.
3. **Decapsulation**: Recover the shared secret using the private key.

&rarr; **KDF**: Key Derivation Function (e.g., a cryptographic hash function)

#### Usage example

1. Bob knows Alice’s public key (e,n).
2. Bob derives a symmetric key as K = KDF(m), in which KDF stands for key derivation function (eg., a cryptographic hash function) and m is a secret “seed” message.
3. Bob sends c = m<sup>e</sup> mod n (ciphertext) to Alice.
4. Alice computes m = c<sup>d</sup> mod n and K = KDF(m).

A KEM does not automatically authenticate the public key. An attacker who substitutes their own public key may perform a man-in-the-middle attack.

**Remember**: Public-key authentication is essential.

### Public Key Distribution

KEM schemes are insecure against man-in-the-middle attacks, **unless a mechanism for trusting public keys is introduced**.

Several techniques have been proposed for the distribution of public keys. Virtually all these proposals can be grouped into the following general schemes:

- **Public announcement**: Users broadcast their public keys
- **Publicly available directory**: Trusted organization maintains public keys
- **Public-key authority**: Trusted authority provides authenticated keys
- **Public-key certificates**: Trusted CA digitally signs public-key information

#### Public Announcement of Public Keys

A user publicly announces their public key.

**Problem**: Anyone could announce a fraudulent public key claiming to belong to someone else.

Therefore, public announcements alone cannot establish trust.

#### Publicly Available Directory

A greater degree of security can be achieved by maintaining a publicly available dynamic directory of public keys. Maintenance and distribution of the public directory would have to be the responsibility of some **trusted entity or organization**.

![publicly available directory](/images/key-distribution/public-directory.png)

1. Directory with a [name,public key] entry for each participant
2. Authenticated communication from user to directory
3. Possibility to replace an existing key with a new one at any time

#### Public-Key Authority

An even stronger solution, where **also the directory owner is authenticated**. A trusted authority provides authenticated public keys.

![public-key-authority](/images/key-distribution/public-key-authority.png)

1. Alice requests Bob's public key.
2. The authority returns an authenticated response.
3. Alice verifies the response.
4. Alice uses Bob's public key.

Timestamps and nonces help protect the exchange against replay attacks.

**Disadvantage**: Frequent requests can overload the authority.

#### Public-Key Certificates

Instead of contacting an authority every time, users obtain digitally signed certificates.

![public-key certificates](/images/key-distribution/publickey-certs.png)

D(PU<sub>auth</sub>, CA) = (T1 || IDA || PU<sub>A</sub>), where T1 is the timestamp

A certificate contains:

- Identity of the owner.
- Owner's public key.
- Information about the issuing authority.
- Digital signature.

Anyone who trusts the issuing authority can verify the certificate. Also, any participant can verify the time validity of the certificate.

## Digital Certificates

A **digital certificate** is an electronic document that binds an identity to a public key.

It is digitally signed by a trusted **Certificate Authority (CA)**.

### Main applications

- HTTPS and TLS.
- VPNs and IPsec.
- Secure email.
- Authentication systems.

> A certificate does not hide the public key. It helps establish trust in the relationship between the public key and its owner.

### Certificate Authority (CA)

A Certificate Authority is a trusted entity that issues and digitally signs certificates.

#### Main responsibilities

- Verify identities according to its policies.
- Issue certificates.
- Sign certificates.
- Manage certificate validity.
- Revoke certificates when necessary.

#### Certificate hierarchy

![Certificate authorities levels](/images/key-distribution/cas-hierarchy.png)

CAs can be organized into multiple levels, where Certificate Authorities (CAs) can be certified by other upper level CAs.

Root CA → Intermediate CA → End-Entity Certificate

**For example:**

1. A browser trusts a Root CA.
2. The Root CA signs an Intermediate CA certificate.
3. The Intermediate CA signs a website certificate.
4. The browser validates the chain of signatures.

This creates a chain of trust.

## X.509 certificates

**X.509** is an international standard defining a framework for public-key certificates and related authentication services.

ITU-T recommendation X.509 is part of the X.500 series of recommendations that define a **directory service**. 

It is widely used in:

- TLS/HTTPS.
- IPsec.
- S/MIME.
- Public Key Infrastructure.

It provides a standardized way to represent certificates so different systems can process and validate them.

> X.509 certificates bind public keys to identities through digitally signed information.

![x.509 certificates signature and verification](/images/key-distribution/x509-certificate.png)

### Structure of X.509

![Fields in X.509 certificate](/images/key-distribution/x509-structure.png)

Standard notation to define a certificate:

**CA <<A>> = CA {V, SN, AI, CA, UCA, A, UA, Ap, TA}**, where

**CA <<A>>** = the certificate of user A issued by CA
**V** = version
**SN** = serial number
**AI** = identifier of the algorithm used to sign the certificate
**CA** = name of the certificate authority
**UCA** = optional unique identifier of the certificate authority
**A** = name of the user
**UA** = optional unique identifier of the user
**Ap** = public key of the user
**TA** = period of validity of the certificate

### Certificate Revocation

A certificate may need to become invalid before its expiration date.

Each CA must maintain a list consisting of all revoked but not expired certificates issued by that CA. This list should also be posted on the directory.

![crl](/images/key-distribution/crl.png)

A Certificate Revocation List (CRL) is a digitally signed list of revoked certificates published by a CA. Systems can check whether a certificate has been revoked.

### Public Key Infrastructure (PKI)

![pki](/images/key-distribution/pki.png)

A **PKI** is the set of hardware, software, people, policies, and procedures needed to create, manage, store, distribute, and revoke digital certificates based on asymmetric cryptography.

**[&larr; Goto Home](../README.md)**
