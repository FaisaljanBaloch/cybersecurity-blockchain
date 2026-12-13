# Public Key Cryptography

## Table of Contents

- [Principles of Public-Key Cryptography](#principles-of-public-key-cryptography)
  - [Main features](#main-features)
  - [Public-Key Cryptography for Confidentiality](#public-key-cryptography-for-confidentiality)
    - [Essential Steps](#essential-steps)
  - [Public-Key Cryptography for Authentication](#public-key-cryptography-for-authentication)
  - [Public-Key Cryptography for Confidentiality and Authentication](#public-key-cryptography-for-confidentiality-and-authentication)
  - [Requirements for Public-Key Cryptography](#requirements-for-public-key-cryptography)
- [Public-Key Cryptanalysis](#public-key-cryptanalysis)
- [RSA](#rsa)
  - [Implementation](#implementation)
  - [Computational Aspects](#computational-aspects)
    - [Considerations](#considerations)
  - [Security of RSA](#security-of-rsa)
    - [Generalized Number Field Sieve (GNFS)](#generalized-number-field-sieve-gnfs)
    - [Shor’s factorization](#shors-factorization)
    - [Important security considerations](#important-security-considerations)

Those cryptographic methods which uses two keys for encryption and decryption. Also referred as `ASymmetric Encryption`.

## Principles of Public-Key Cryptography

Public-key cryptography is the greatest and perhaps the only true revolution in the entire history of cryptography.

Public-key algorithms are based on **mathematical functions** rather than on substitution and permutation.

More important, public-key cryptography is **asymmetric**, involving the use of two separate keys (a **public key** and a **private key**).

&rarr; As practical implementations (e.g., RSA) are computationally expensive, public-key cryptography is restricted to two main problems:

- **key distribution**
- **digital signatures**

### Main features

- it is computationally infeasible to determine the decryption key given only knowledge of the cryptographic algorithm and the encryption key
- either of the two related keys can be used for encryption, with the other used for decryption

### Public-Key Cryptography for Confidentiality

![asymmetric encryption for confidentiality](/images/public-key-cryptography/asymmetric-encr.png)

#### Essential Steps

- Each user generates a pair of keys to be used for the encryption and decryption of messages.
- Each user places one of the two keys in a public register or other accessible file. This is the public key. The companion key is kept private.
- If Bob wishes to send a confidential message to Alice, Bob encrypts the message using Alice’s public key: `Y = E(PU<sub>a</sub>, X)`
- When Alice receives the message, she decrypts it using her private key: `X = D(PR<sub>a</sub>, Y)`. No other recipient can decrypt the message because only Alice knows Alice’s private key.

### Public-Key Cryptography for Authentication

![public-key for authentication](/images/public-key-cryptography/asymmetric-auth.png)

- In this case, Bob prepares a message for Alice and encrypts it using his private key before transmitting it: `Y = E(PR<sub>b</sub>, X)`
- Alice can decrypt the message using Bob's public key: `X = D(PU<sub>b</sub>, Y)`. Because the message was encrypted using Bob’s private key, only Bob could have prepared the message.
- Therefore, the entire encrypted message serves as a **digital signature**.
- In addition, it is impossible to alter the message without access to Bob’s private key, so the message is authenticated both in terms of data origin and in terms of data integrity.

More efficiently: **encrypt a small block of bits** (called an **authenticator**) that is a function of the document.

### Public-Key Cryptography for Confidentiality and Authentication

![Public key for confidentiality and auth](/images/public-key-cryptography/publickey-auth-conf.png)

Z = E(PU<sub>b</sub>,E(PR<sub>a</sub>, X))
X = D(PU<sub>a</sub>,D(PR<sub>b</sub>, Z))

### Requirements for Public-Key Cryptography

- It is computationally **easy** for Alice / Bob to generate its key pair
- It is computationally **easy** for Alice, knowing Bob’s public key and the message M to be encrypted, to generate the corresponding ciphertext: `C = E(PUb, M)`
- It is computationally **easy** for Bob to decrypt the ciphertext using the private key to recover the original message: `M = D(PRb, C) = D(PRb, E(PUb, M))`
- It is computationally **infeasible** for an adversary, knowing the public key, PUb, to determine the private key, PRb.
- It is computationally **infeasible** for an adversary, knowing the public key, PUb, and a ciphertext, _C_, to recover the original message _M_.

An **easy problem** is a problem that can be solved in **polynomial time** as a function of input length.

An **infeasible problem** is a problem such that the effort to solve it grows **faster than polynomial time** as a function of input size.

Only a few algorithms (RSA, elliptic curve cryptography, Diffie–Hellman) have received widespread acceptance in the several decades since the concept of public-key cryptography was proposed.

All these algorithms are based on a **trapdoor one-way function**, i.e., a family of invertible functions f<sub>k</sub> such that:
a. Y = f<sub>k</sub>(X) easy, if k and X are known
b. X = f<sub>k</sub><sup>-1</sup>(Y) easy, if k and Y are known
c. X = f<sub>k</sub><sup>-1</sup>(Y) infeasible, if Y is known but k is not known

## Public-Key Cryptanalysis

1. The countermeasure against **brute-force attacks** is to **use large keys**. Unfortunately, large keys make public-key encryption/decryption too slow for general-purpose use.
2. Find some way to **compute the private key given the public key**. To date, it has not been mathematically proven that this form of attack is infeasible for a particular public-key algorithm. Thus, any given algorithm, including the widely used RSA algorithm, is suspect.
3. **Probable message attack**. Suppose, for example, that a message were to be sent that consisted solely of a 56-bit DES key. An adversary could encrypt all possible 56-bit DES keys using the public key and could discover the encrypted key by matching the transmitted ciphertext. Countermeasure: append some random bits to such simple messages.

## RSA

Plaintext is encrypted in blocks, with each block having size _i_ such that _2i < n ≤ 2i+1_, for some number _n_.

Plaintext block _M_ and ciphertext block _C_.

- **Encryption**: C = M<sup>e</sup> mod n
- **Decryption**: M = C<sup>d</sup> mod n = (M<sup>e</sup>)<sup>d</sup> mod n = M<sup>ed</sup> mod n

Both sender and receiver must know the value of n. The sender knows the value of e, and only the receiver knows the value of d.

- Public key of the receiver: **PU = {e,n}**
- Private key of the receiver: **PR = {d,n}**
- Key size: N = # bits of n and (NIST recommends N=2048 until year 2030)

### Implementation

How to get e,d,n such that M<sup>ed</sup> mod n = M for all M < n?

1. Pick **p,q primes** and keep them secret.
2. Calculate n = pq.
3. Calculate the **trapdoor key ϕ(n) = (p-1)(q-1)** and keep it secret.
4. Choose e, with **GCD(ϕ(n),e) = 1** and 1 < e < ϕ(n).
5. Calculate **d ≡ e-1 (mod ϕ(n))** and keep it secret.

> Knowing e and n, but not the "trapdoor key" ϕ(n), it should be infeasible to compute _d_.

### Computational Aspects

Both encryption and decryption in RSA involve **raising an integer to an integer power, mod n**.

If the exponentiation was done over the integers and then reduced modulo n, the intermediate values would be enormous.

Fortunately, we can make use of a property of modular arithmetics:

`[(a mod n) × (b mod n)] mod n = (a × b) mod n`

As a consequence:

![Modular arithmetic simplified](/images/public-key-cryptography/rsa-modular-math.png)

#### Considerations

- In order to prevent the discovery of p and q by exhaustive methods, these primes must be chosen from a sufficiently large set (i.e., p and q must be large numbers).
- On the other hand, the method used for finding large primes must be reasonably efficient.
- At present, there are no useful techniques that yield arbitrarily large primes, so some other means of tackling the problem is needed.
- The procedure that is generally used is to pick at random an odd number of the desired order of magnitude and **test whether that number is prime**. If not, pick successive random numbers until one is found that tests prime.

**Prime number theorem (PNT)**: the primes near x are spaced on the average one every ln(x) integers.

Thus, on average, one would have to test about **ln(x)/2** integers before a prime is found.

Example: for a prime on the order of magnitude of 2<sup>200</sup>, about 70 trials are needed.

To speed up the operation of the RSA algorithm using the public key, **a specific choice of e is usually made**. The most common choice is 65537 (2<sup>16</sup> + 1); two other popular choices are 3 and 17.

If a value of e is selected first and the primes p and q are generated, it may turn out that GCD(ϕ(n), e) ≠ 1. In that case, the user must reject the p, q values and generate a new p, q pair.

We cannot similarly choose a small constant value of d for efficient operation. A small value of d is vulnerable to a brute-force attack and to other forms of cryptanalysis.

### Security of RSA

Five possible approaches to attacking the RSA algorithm:

- Brute force
- Mathematical attacks
- Timing attacks
- Hardware fault-based attacks
- Chosen ciphertext attacks

Defense against brute-force attacks: use a large key space.

> The larger the number of bits of d, the better (but also, the slower the system will run).

#### Generalized Number Field Sieve (GNFS)

Current best factorization algorithm, whose running time is O(exp(cN<sup>1/3</sup>(logN)<sup>2/3</sup>)) for factoring an integer consisting of N bits.

#### Shor’s factorization 

An algorithm for quantum computers, which has running time **O(N<sup>3</sup>)**, but requires several thousand qubits to factor RSA integers.

#### Important security considerations

1. p and q should differ in length by only a few digits
2. Both (p-1) and (q-1) should contain a large prime factor
3. GCD(p-1,q-1) should be small

Moreover, it has been demonstrated that if e < n and d < n<sup>1/4</sup>, then d can be easily determined.

**[&larr; Goto Home](../README.md)**
