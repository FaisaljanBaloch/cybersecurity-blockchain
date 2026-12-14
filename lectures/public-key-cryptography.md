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
  - [Possible Attacks on RSA](#possible-attacks-on-rsa)
    - [Timing attack](#timing-attack)
    - [Hardware fault-based attacks](#hardware-fault-based-attacks)
    - [Chosen ciphertext attack (CCA)](#chosen-ciphertext-attack-cca)
- [Diffie-Hellman Key Exchange](#diffie-hellman-key-exchange)
  - [Mathematical aspects](#mathematical-aspects)
    - [Example](#example)
  - [Man-in-the-Middle Attack](#man-in-the-middle-attack)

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

Moreover, it has been demonstrated that if e < n and d < n<sup>1/4</sup>, then _d_ can be easily determined.

### Possible Attacks on RSA

#### Timing attack

A snooper can determine a private key by keeping track of how long a computer takes to decipher messages.

There are simple countermeasures to prevent this attack:

- **Constant exponentiation time**: Ensure that all exponentiations take the same amount of time before returning a result.
- **Random delay**: Add a random delay to the exponentiation algorithm to confuse the timing attack.
- **Blinding**: Multiply the ciphertext by a random number before performing exponentiation. Such as
  - Generate a secret random number _r_ between 0 and _n-1_.
  - Compute C' = Cr<sup>e</sup> mod n, where e is the public exponent.
  - Compute M' = (C')<sup>d</sup> mod n with the ordinary RSA implementation.
  - Compute M = M'r<sup>-1</sup> mod n.
  - The last step is correct, because r<sup>ed</sup> mod n = r mod n.

#### Hardware fault-based attacks

These attacks require that the _attacker has physical access to the target machine_ and that the attacker is able to _directly control the input power to the processor_.

The attack induces faults in the _signature computation by reducing the power_ to the processor. The faults cause the software to produce invalid signatures, which can then be analyzed by the attacker to recover the private key.

Such an analysis has been demonstrated by extracting a 1024-bit private RSA key in approximately _100 hours_, using a commercially available microprocessor.

#### Chosen ciphertext attack (CCA)

The adversary exploits properties of RSA and selects blocks of data that, when processed using the target's private key, yield information needed for cryptanalysis.

For example, consider the following property of RSA:
`E(PU, M1) × E(PU, M2) = E(PU, [M1 × M2])`

Decrypt C = Me mod n using CCA as follows:

1. Compute X = (C × 2e) mod n.
2. Submit X and receive back Y = Xd mod n.

Note that X = (2M)e mod n; therefore, Y = (2M) mod n. From this, we can deduce M.

To overcome CCA, practical RSA-based cryptosystems randomly pad the plaintext prior to encryption.

RSA Security recommends modifying the plaintext using a procedure known as **optimal asymmetric encryption padding (OAEP)**.

## Diffie-Hellman Key Exchange

The purpose of the algorithm is to enable two users to securely exchange a key that can then be used for subsequent symmetric encryption of messages.

It is less general than RSA: it does neither encryption nor signature. And it depends for its effectiveness on the difficulty of computing **discrete logarithms**.

### Mathematical aspects

A **primitive root** of a prime number p is one whose powers modulo p generate all the integers from 1 to _p-1_.

If a is a primitive root of the prime number p, then the numbers:

`a mod p, a<sup>2</sup> mod p, …, a<sup>p<sup>-1</sup> mod p`

are distinct integers from 1 through p-1 in some permutation.

For any integer b and a primitive root a of prime number p, we can find a unique exponent i such that

`b ≡ a<sup>i</sup> (mod p) where 0 ≤ i ≤ (p - 1)`

The exponent i is referred as the **discrete logarithm** of b for the base a, mod p.

There are two publicly known numbers: a prime number `q` and a integer `α` that is a primitive root of `q`.

![diffie-hellman key exchange](/images/public-key-cryptography/diffie-hellman.png)

> The result is that Alice and Bob have exchanged a secret value, which can be used as shared **symmetric secret key**.

#### Example

q = 353, α = 3
XA = 97, XB = 233
YA = 3<sup>97</sup> mod 353 = 40
YB = 3<sup>233</sup> mod 353 = 248

> K = 248<sup>97</sup> mod 353 = 40<sup>233</sup> mod 353 = 160

&rarr; The security of the Diffie-Hellman key exchange lies in the fact that, while it is relatively **easy** to calculate exponentials modulo a prime, it is very difficult to calculate discrete logarithms. For large primes, the latter task is considered **infeasible**.

### Man-in-the-Middle Attack

![diffie-hellman man-in-middle attack](/images/public-key-cryptography/diffhellman-mim-attack.png)

All future communication between Bob and Alice is compromised in the following way.

1. Alice sends an encrypted message M: E(K2, M).
2. Darth intercepts the encrypted message and decrypts it to recover M.
3. Darth sends Bob E(K1, M) or E(K1, M'), where M' is any message. In the first case, Darth simply wants to eavesdrop on the communication without altering it. In the second case, Darth wants to modify the message going to Bob.

> Hence, Alice needs Darth to send a message to Bob.

The Diffie-Hellman key exchange protocol is vulnerable to such an attack because it does not authenticate the participants (in particular, the public keys YA and YB).

This vulnerability can be overcome with the use (both are necessary!)

- digital signatures
- public-key certificates

**[&larr; Goto Home](../README.md)**
