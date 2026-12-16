# Post Quantum Cryptography (PQC)

## Table of Contents

- [Lattice-based cryptography](#lattice-based-cryptography)
  - [ML-KEM](#ml-kem)
  - [ML-DSA](#ml-dsa)
  - [Hash-based digital signature algorithms](#hash-based-digital-signature-algorithms)
    - [Drawbacks](#drawbacks)
- [Quantum Key Distribution (QKD)](#quantum-key-distribution-qkd)
  - [BB84 Protocol](#bb84-protocol)

PQC is concerned with the development of asymmetric cryptographic algorithms that are secure against the potential development of quantum computers.

## Lattice-based cryptography

hese schemes relatively simple, efficient, and highly parallelizable.

An `m-dimensional` lattice of rank n is the set of vectors that can be expressed as the sum of integer multiples of a specific set of n linearly independent vectors, collectively called the basis of the lattice.

![lattice-based cryptography](/images/pqc/lattice-based-crypto.png)

The essence of lattice-based cryptographic algorithms is to exploit hard problems in lattices.

**Closest Vector Problem (CVP)**: given a basis of a lattice L and a vector v in ℝ<sup>m</sup> (not part of the lattice, in general), find a lattice vector that minimizes the distance to v.

**Shortest Vector Problem (SVP)**: find the shortest non-zero vector within a lattice.

**Learning With Errors (LWE)**: infer a linear n-ary function f(x) over a finite ring from given samples f(x<sub>i</sub>) some of which may be erroneous; its hardness depends on the hardness of SVP (any LWE instance can be reduced to an SVP instance)

![ML-KEM and ML-DSA schemes](/images/pqc/mlkem-mldsa.jpg)

### ML-KEM

ML-KEM is based on LWE problem:

**Key Generation**:

- Alice generates a public matrix **A** and a noisy vector **b = As + e**, where **s** is the private key and **e** is a small error
- Alice publishes the public key {**A,b**} and keeps **s** secret (private key)

**Encapsulation**:

- Bob uses {**A,b**} (public key) to generate a ciphertext **c** obfuscated by new noise and derives a symmetric key **k** (doesnot send they key)
- Bob sends **c** (ciphertext) to Alice

**Decapsulation**:

- Alice uses **s** (her private key) to clean **c** (ciphertext) and derive the symmetric key **k**.

> Cleaning **c** without **s** is very hard even for a quantum computer!

### ML-DSA

ML-DSA is also based on the LWE (learning with errors) problem.

**Key Generation**:

- Alice generates a public matrix **A** and a noisy vector **b = As + e**, where **s** is th private key and **e** is a small error.
- Alice publishes the public key {**A,b**} and keeps **s**

**Sign**:

- Alice uses **s** (private key), the message digest, and a random vector to generate a signature **σ** (digital signature).
- Alice sends the message and **σ** (digital signature) to Bob

**Verify**:

- Bob uses {**A,b**} (public key) to verify the signature **σ** (digital signature)

### Hash-based digital signature algorithms

**Lamport’s signature scheme**:

1. The signer uses a hash function H() to compute b-bit H(m), where m is the message
2. The signer generates 2b secret bit strings, two for each bit location k in H(m): S<sub>0,k</sub> and S<sub>1,k</sub>
3. Private key = {(S<sub>0,k</sub> ; S<sub>1,k</sub>), k = 1,…,b}
4. Public key = {(H(S0,k) ; H(S1,k)), k = 1,…,b}
5. Signature generation: if the k-th bit of H(m) is 0, the k-th element of the signature LS is S0,k, otherwise it is S1,k
6. **Signature verification**: the verifier calculates H(m); if the k-th bit is 0, then pick H(S0,k) from the public key, otherwise pick H(S1,k); if these match the signature, the signature is valid.

#### Drawbacks

1. The signature reveals 1/2 private key; therefore, it is not secure to use the same key pair more than once.
2. Both keys are quite long

## Quantum Key Distribution (QKD)

Core idea of QKD is to leverage quantum mechanics to detect the presence or absence of an eavesdropper, while Alice and Bob **exchange quantum states with the purpose to create a shared secret key**.

**Major examples**:

- BB84
- E91
- BBM92

### BB84 Protocol

![bb84 protocol](/images/pqc/bb84.png)

1. Alice sends a series of qubits to Bob. Such qubits encode bits using either the computational or diagonal basis. The sequence of bits and the sequence of chosen bases are both random.
2. Bob measures each of the qubits he receives using a randomly chosen basis, either computational or diagonal.
3. At this point, Alice and Bob hold a pair of classical bit strings (x0,..,xn;y0,..,yn), denoted as raw key pair.
4. **Sifting**: Bob and Alice exchange the sequences of bases they chose. For each pair of bits (xi,yi), if the corresponding bases match, the pair is kept. Otherwise, the pair is discarded.
5. **Parameter estimation**: Alice and Bob compare some (small) randomly chosen sets of bits, in order to get a guess for the error rate, i.e., the fraction of positions in which their bit strings do not match. If the error rate is too large (which may indicate the presence of Eve) Alice and Bob abort the protocol. Otherwise, let (x'0,..,x'm;y'0,..,y'm) be the remaining parts of the raw keys.
6. **Information reconciliation**: Alice sends certain error correcting information to Bob, allowing him to compute a guess for (x'0,..,x'm).
7. **Privacy amplification**: Alice and Bob turn (x'0,..,x'm) into a shorter but more secure key, using a hashing procedure.

**[&larr; Goto Home](../README.md)**
