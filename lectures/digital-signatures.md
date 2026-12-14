# Digital Signatures

## Table of Contents

- [Principles of Digital Signatures](#principles-of-digital-signatures)
  - [Disputes with only MAC](#disputes-with-only-mac)
  - [Properties of a digital signature](#properties-of-a-digital-signature)
- [Types of Attacks againts Digital Signatures](#types-of-attacks-againts-digital-signatures)
  - [Key-only attack](#key-only-attack)
  - [Known message attack](#known-message-attack)
  - [Generic chosen message attack](#generic-chosen-message-attack)
  - [Directed chosen message attack](#directed-chosen-message-attack)
  - [Adaptive chosen message attack](#adaptive-chosen-message-attack)
- [Digital Signature Forgery](#digital-signature-forgery)
- [Digital Signature Requirements](#digital-signature-requirements)
- [Digital Signature + Confidentiality](#digital-signature--confidentiality)
- [RSA Digital Signature Scheme](#rsa-digital-signature-scheme)
- [Elgamal Digital Signature Scheme](#elgamal-digital-signature-scheme)
  - [Generate of key pairs](#generate-of-key-pairs)
  - [Signing a message](#signing-a-message)
  - [Verification of a signature](#verification-of-a-signature)
  - [Example of Elgamal Signature scheme](#example-of-elgamal-signature-scheme)
- [Schnorr Digital Signature Scheme](#schnorr-digital-signature-scheme)
  - [Generate of key pairs](#generate-of-key-pairs-1)
  - [Creating a digital signature](#creating-a-digital-signature)
  - [Verification of the sign](#verification-of-the-sign)
- [NIST Digital Signature Standard (DSS)](#nist-digital-signature-standard-dss)
  - [Digital Signature Algorithm (DSA)](#digital-signature-algorithm-dsa)
    - [Global public-key components (PUG)](#global-public-key-components-pug)
    - [Private key](#private-key)
    - [Public key](#public-key)
    - [Per-message secret number](#per-message-secret-number)
  - [Signing a message](#signing-a-message-1)
  - [Verifying the signature](#verifying-the-signature)

The **most important** development from the work on public-key cryptography is the digital signature.

Suppose that Bob wants to send a message to Alice. Although it is not important that the message be kept secret, **Bob wants Alice to be certain that the message is indeed from him**.

![Digital signatures](/images/digital-signatures/digital-signature.png)

For this purpose, **Bob uses a secure hash function**, such a SHA-512, to generate a hash value for the message. That hash value, together with Bob’s private key serves as input to a **digital signature generation algorithm**, which produces a short block that functions as a digital signature.

## Principles of Digital Signatures

When Alice receives the message plus signature, she (1) calculates a hash value for the message; (2) provides the hash value and Bob’s public key as inputs to **a digital signature verification algorithm**.

If the algorithm returns the result that the signature is valid, Alice is assured that the **message must have been signed by Bob**. No one else has Bob’s private key and therefore no one else could have created a signature that could be verified for this message with Bob’s public key.

In addition, it is impossible to alter the message without access to Bob’s private key, so **the message is authenticated both in terms of data origin and in terms of data integrity**.

### Disputes with only MAC

![mac based on a shared secret key](/images/digital-signatures/mac-without-ds.png)

Consider the following disputes that could arise:

1. Bob may forge a different message and claim that it came from Alice. Bob would simply have to create a message and append an authentication code using the key that Alice and Bob share.
2. Alice can deny sending the message. Because it is possible for Bob to forge a message, there is no way to prove that Alice did in fact send the message.

### Properties of a digital signature

- It must verify the author and the date and time of the signature.
- It must authenticate the contents at the time of the signature.
- It must be verifiable by third parties, to resolve disputes.

> Thus, the digital signature function must include the **message authentication** function but also the **non-repudiation function!**

- Message authentication alone protects two parties that exchange messages against malicious third parties.
- Digital signature protects the two parties also against each other.

## Types of Attacks againts Digital Signatures

A = user being attacked
C = attacker

### Key-only attack

C only knows A’s public key.

### Known message attack

C has a set of messages and their signatures.

### Generic chosen message attack

C obtains from A valid signatures for chosen messages that do not depend on PU<sub>A</sub>.

### Directed chosen message attack

Similar to the generic one, but the list of messages to be signed is chosen based on PU<sub>A</sub>.

### Adaptive chosen message attack

C may request from A signatures of messages that depend on previously obtained message-signature pairs.

## Digital Signature Forgery

1. **Total break**: C determines A's private key
2. **Universal forgery**: C finds an algorithm that provides way of constructing valid signatures on arbitrary messages.
3. **Selective forgery**: C forges a signature for a particular message chosen by C.
4. **Existential forgery**: C forges a signature for at least one message; C has no control over the message.

(with a non-negligible probability)

## Digital Signature Requirements

- The signature must be a bit pattern **that depends on the message being signed**
- The signature must use some information only known to the sender to prevent both forgery and denial
- It must be relatively **easy** to produce the digital signature
- It must be relatively **easy** to recognize and verify the digital signature
- It must be computationally **infeasible** to forge a digital signature
- It must be practical to retain a copy of the digital signature in storage

## Digital Signature + Confidentiality

Confidentiality can be provided by encrypting the entire message plus signature with a shared secret key (symmetric encryption).

> it is important to perform the signature function first, and then an outer confidentiality function.

In case of dispute, some third party must view the message and its signature. If the signature is calculated on an encrypted message, then the third party also needs access to the decryption key to read the original message.

If the signature is the inner operation, then the recipientcan store the plaintext message and its signature for later use in dispute resolution.

## RSA Digital Signature Scheme

In the RSA approach, the **message** to be signed is input to a hash function that **produces a secure hash code** of fixed length. This hash code is then encrypted using the sender’s private key to form the signature. Both the message and the signature are then transmitted.

![rsa and digital signature](/images/digital-signatures/rsa-digital-sign.png)

The recipient takes the message and produces a hash code. The recipient also decrypts the signature using the sender’s public key. If the calculated hash code matches the decrypted signature, the signature is accepted as valid.

## Elgamal Digital Signature Scheme

Recall that if α is a primitive root of the prime number q, then the numbers (from Diffi-Hellman)

α mod q, α<sup>2</sup> mod q, …, α<sup>q-1</sup> mod q

are distinct integers from 1 through q-1 in some permutation.

It can be shown that, if α is a primitive root of q, then:

1. For any integer m, α<sup>m</sup> ≡ 1 (mod q) iff m ≡ 1 (mod q-1)
2. For any integers i, j, α<sup>i</sup> ≡ α<sup>j</sup> (mod q) iff i ≡ j (mod q-1)

> Basically, it uses diffie-hellman to create digital signatures

### Generate of key pairs

**USER A:**

1. Generate a random integer X<sub>A</sub>, such that 1 < XA < q - 1
2. Compute Y<sub>A</sub> = α<sup>XA</sup> mod q
3. A’s private key is XA; A’s public key is {q, α, YA}

Computing X<sub>A</sub> from Y<sub>A</sub> is considered to be infeasible, as it requires to solve a **discrete logarithm problem**.

### Signing a message

To sign a message M, user A first computes the hash m = H(M), such that m is an integer in the range 0 ≤ m ≤ q-1.

To form the signature:

1. Choose a random integer K such that 1 ≤ K ≤ q-1 and GCD(K, q-1) = 1
2. Compute S1 = α<sup>K</sup> mod q
3. Compute K<sup>-1</sup> mod (q-1)
4. Compute S2 = K<sup>-1</sup>(m - X<sub>A</sub>S<sub>1</sub>) mod (q-1)
5. The digital signature consists of the pair (S1,S2)

### Verification of a signature

Any user B can verify the signature as follows:

1. Compute V1 = α<sup>m</sup> mod q
2. Compute V2 = (Y<sub>A</sub>)<sup>S1</sup>(S1)<sup>S2</sup> mod q
3. The digital signature is valid if V1 = V2

### Example of Elgamal Signature scheme

![example of elgamal signature scheme](/images/digital-signatures/elgamal-scheme.png)

## Schnorr Digital Signature Scheme

The Schnorr scheme minimizes the message-dependent amount of computation required to generate a signature. Unlike Elgamal where we needed the size of hash of the message.

The main work for signature generation does not depend on the message and can be done during the idle time of the processor.

The scheme is based on using a prime p, with p-1 having a prime factor q of appropriate size.

Typically, p is a **1024-bit** number, and q is a **160-bit** number.

### Generate of key pairs

User A generates a private/public key pair as follows:

1. Choose primes p and q, such that q is a prime factor of p-1.
2. Choose an integer a, such that a<sup>q</sup> ≡ 1 (mod p).
3. Choose a random integer s with 0 < s < q; s is the private key.
4. Calculate v = a<sup>-s</sup> mod p; v is the public key.

&rarr; a, p, q are public.

### Creating a digital signature

With s and v, user A generates a signature for message M as follows:

1. Choose a random integer r with 0 < r < q; compute x = a<sup>r</sup> mod p
2. Concatenate M with x and hash the result to compute the value e:
   e = H(M || x)
3. Compute y = (r + se) mod q
4. The digital signature consists of the pair (e,y)

### Verification of the sign

Any other user can verify the signature as follows:

1. Compute x’ = a<sup>y</sup>v<sup>e</sup> mod p
2. Verify that e = H(M || x’)

Proof:

![schnorr algorithm proof](/images/digital-signatures/schnorr-eq-proof.png)

## NIST Digital Signature Standard (DSS)

Based on an algorithm known as **DSA (Digital Signature Algorithm)** that derives from the Elgamal and Schnorr schemes.

Also in this case, security depends on difficulty of computing **discrete logarithms**.

![Digital signature standard dss](/images/digital-signatures/dss.png)

The hash code is provided as input to a signature function along with a random number k generated for this particular signature.

The signature function also depends on the sender’s private key and a set of parameters that may be shared between different users of the system. We can consider this set to constitute a global public key (PU<sub>G</sub>). The result is a signature consisting of two components, labeled s and r.

**Verification**:

At the receiving end, the hash code of the incoming message is generated. The hash code and the signature are inputs to a verification function.

The verification function also depends on the global public key as well as the sender’s public key, which is paired with the sender’s private key. The output of the verification function is a value that is equal to the signature component r if the signature is valid.

### Digital Signature Algorithm (DSA)

#### Global public-key components (PUG)

- p prime number where 2<sup>L-1</sup> < p < 2<sup>L</sup>, for 512 ≤ L ≤ 1024 and L a multiple of 64;
- q prime divisor of (p-1), N-bit long, such that 2<sup>N-1</sup> < q < 2<sup>N</sup>
- `g = h<sup>(p-1)/q</sup>` mod p > 1, where h is an integer, 1 < h < (p-1)

#### Private key

x random or pseudorandom integer, with 0 < x < q

#### Public key

y = g<sup>x</sup> mod p

#### Per-message secret number

k random or pseudorandom integer, with 0 < k < q (should be unique for each signing)

### Signing a message

![signing using DSS](/images/digital-signatures/signing-using-dss.png)

- r = (g<sup>k</sup> mod p) mod q
- s = [k<sup>-1</sup> (H(M) + xr)] mod q
- **Signature = (r,s)**

### Verifying the signature

![verifying dss signature](/images/digital-signatures/dss-sign-verification.png)

- w = s-1 mod q
- u1 = [H(M’)w)] mod q
- u2 = r’w mod q
- v = [(g<sup>u1</sup>y<sup>u2</sup>) mod p] mod q
- TEST: v = r’ (if v is equal to r')

where M’, r’, s’ are received versions of M, r, s

**[&larr; Goto Home](../README.md)**
