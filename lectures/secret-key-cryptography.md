# Secret Key Cryptography

## Table of Contents

- [Cryptography](#cryptography)
- [Cryptanalysis](#cryptanalysis)
  - [Ciphertext only or recognizable plaintext attack](#ciphertext-only-or-recognizable-plaintext-attack)
  - [Known plaintext attack](#known-plaintext-attack)
  - [Chosen plaintext/ciphertext attack](#chosen-plaintextciphertext-attack)
  - [Computational and unconditional security](#computational-and-unconditional-security)
    - [Computationally secure](#computationally-secure)
    - [Unconditionally secure](#unconditionally-secure)
- [Classical Encryption Techniques](#classical-encryption-techniques)
  - [Caesar cipher](#caesar-cipher)
  - [Monoalphabetic ciphers](#monoalphabetic-ciphers)
  - [Multiletter ciphers](#multiletter-ciphers)
  - [Polyalphabetic ciphers](#polyalphabetic-ciphers)
  - [Vernam Cipher](#vernam-cipher)
  - [One-time pad (OTP)](#one-time-pad-otp)
  - [Row transposition ciphers](#row-transposition-ciphers)
- [Block and stream ciphers](#block-and-stream-ciphers)
  - [Stream Cipher](#stream-cipher)
  - [Block Cipher](#block-cipher)
  - [Ideal Block Cipher](#ideal-block-cipher)
  - [Feistel cipher](#feistel-cipher)
  - [Confusion vs. Diffusion](#confusion-vs-diffusion)
  - [The algorithm](#the-algorithm)
  - [Data Encryption Standard (DES)](#data-encryption-standard-des)
    - [Encryption](#encryption)
    - [Decryption](#decryption)
    - [Strengths of DES](#strengths-of-des)
  - [Double DES](#double-des)
  - [Triple DES (3DES)](#triple-des-3des)
- [Advanced Encryption Standard (AES)](#advanced-encryption-standard-aes)
  - [General Structure](#general-structure)
  - [Detailed structure](#detailed-structure)
  - [Finite field arithmetic](#finite-field-arithmetic)
    - [Irreducible polynomial](#irreducible-polynomial)
  - [SubBytes](#subbytes)

![Symmetric encryption](/images/secret-key-cryptography/symmetric-encryption.png)

Those methods that use the same single secret key to encrypt and decrypt data.
Commonly known as `Symmetric encryption`.

## Cryptography

The study of mathematical techniques related to information security in the presence of third party adversaries.

- **plaintext**: An original message.
- **ciphertext**: coded or encrypted message.
- **encipherment/encryption**: The process of converting from plaintext to ciphertext.
- **decipherment/decryption**: restoring the plaintext from the ciphertext.
- **cryptographic system**: A scheme used for encryption. Also, referred as `Cipher`.
- **Secret Key**: a value independent of the plaintext and of the
  algorithm. The algorithm will produce a different output depending
  on the specific key being used at the time.

&rarr; Cryptographic systems are characterized by three independent dimensions:

1. the **type of reversible operations** used for transforming
   plaintext to ciphertext ([substitutions][substitutions] and [transpositions][transpositions])
2. the **number of keys used** (secret key cryptography vs. public key cryptography)
3. the **way in which the plaintext is processed** (block cipher vs. stream cipher)

**Note.** we do not have to keep the algorithm secret, we need only
to keep the key secret.

## Cryptanalysis

Techniques used for deciphering a message without any knowledge of the enciphering details.

- Attacks **exploit the characteristics of the algorithm** to attempt
  to deduce a specific plaintext or to deduce the key being used.
- **Brute force attack** - the attacker tries every possible key on a
  piece of ciphertext until an intelligible translation into plaintext is obtained.
- **Side channel attack** - any attack based on information gained
  from the physical implementation of a cryptosystem, rather than theoretical weaknesses in the algorithms.

#### Ciphertext only or recognizable plaintext attack

The opponent has seen (and presumably stored) some ciphertext
that can be analyzed, and he/she should be able to recognize
when he/she has succeeded.

#### Known plaintext attack

The opponent knows a {plaintext, ciphertext} pair.
From that pairs, the attacker can try to figure out the mapping of
some fraction of the text.

#### Chosen plaintext/ciphertext attack

The opponent can choose any plaintext and get the corresponding
ciphertext from the system (or the contrary).

### Computational and unconditional security

An encryption scheme is said to be,

#### Computationally secure

if either of the following two criteria are met.

- The cost of breaking the cipher exceeds the value of the encrypted information.
- The time required to break the cipher exceeds the useful lifetime of the information.

#### Unconditionally secure

If it is secure against adversaries with unlimited computing resources and time.

## Classical Encryption Techniques

### Caesar cipher

The earliest known, and the simplest, use of a substitution cipher
was by Julius Caesar. The Caesar cipher involves replacing each
letter of the alphabet with the letter standing three places further
down the alphabet.

### Monoalphabetic ciphers

Based on permutations of the 26 alphabetic characters.
There are 26! = 26x25x24x..2x1 > 4x1026 possible keys.
However, the opponent has another line of attack: exploiting the
regularities of the language.

### Multiletter ciphers

The best-known multiletter cipher is the `Playfair`, which treats
digrams in the plaintext as single units and translates these units
into ciphertext digrams.

### Polyalphabetic ciphers

Another way to improve on the simple monoalphabetic technique
is to use different monoalphabetic substitutions as one proceeds
through the plaintext message.

### Vernam Cipher

![vernam cipher](/images/secret-key-cryptography/vernam-cipher.png)

- the key k={k0,k1,…,kn-1} is as long as the plaintext
- ciphertext contains no statistical relationship to the plaintext
- In case of alphabet {0,1}:
  - `ciphertext = plaintext ⊕ key`
  - `plaintext = ciphertext ⊕ key`

### One-time pad (OTP)

Vernam cipher is also known as One-time pad. If a new truly random key k is used for each message we obtain OTP. And the cipher will be unconditionally secure (unbreakable).

### Row transposition ciphers

Write the message in a rectangle, row by row, and read the
message off, column by column, but permute the order of the
columns. The order of the columns then becomes the key to the
algorithm.

## Block and stream ciphers

### Stream Cipher

![stream-cipher](/images/secret-key-cryptography/stream-cipher.png)

A stream cipher is one that encrypts a digital data stream one bit
or one byte at a time.

### Block Cipher

![Block cipher](/images/secret-key-cryptography/block-cipher.png)

The one in which a block of plaintext is treated as a
whole and used to produce a ciphertext block of equal length.
Typically, a block size of 64 or 128 bits is used.

- The vast majority of network-based symmetric cryptographic
  applications make use of block ciphers.

#### Ideal Block Cipher

A theoretical cryptographic model where each secret key selects an independent, uniformly random permutation over all possible blocks of a fixed size.

### Feistel cipher

![Feistel cipher](/images/secret-key-cryptography/feistel-cipher.png)

It proposed to approximate the ideal block cipher by utilizing
the concept of a product cipher.

- **Product cipher**: A product cipher is the execution of two or more simple ciphers in
  sequence in such a way that the final result or product is
  cryptographically stronger than any of the component ciphers.
- The essence of the approach is to develop a block cipher with a
  **key length of k bits** and a **block length of n bits**, allowing a
  total of 2k possible transformations (one for each of the possible
  keys), rather than the 2n! transformations available with the ideal
  block cipher.
- **Substitution**: ach plaintext element or group of elements is
  uniquely replaced by a corresponding ciphertext element or
  group of elements.
- **Permutation**: A sequence of plaintext elements is replaced by a
  permutation of that sequence. That is, no elements are added or
  deleted or replaced in the sequence, rather the order in which the
  elements appear in the sequence is changed.

#### Confusion vs. Diffusion

In cryptography, `confusion` hides the relationship between the key and the ciphertext, while `diffusion` hides the relationship between the plaintext and the ciphertext.

&rarr; In **diffusion**, the statistical structure of the plaintext is dissipated
into long-range statistics of the ciphertext. This is achieved by
having each plaintext digit affect the value of many ciphertext
digits; generally, this is equivalent to having each ciphertext digit
be affected by many plaintext digits.

#### The algorithm

1. The inputs to the encryption algorithm are a plaintext block of length n=2w bits and a key K.
2. The plaintext block is divided into two halves,
   LE0 and RE0.
3. The two halves of the data pass
   through several rounds of processing (all rounds
   have the same structure: substitution + permutation) and then combine to produce the
   ciphertext block.
4. Each round i has as inputs LEi-1 and REi-1 derived from the previous round, as well as a
   subkey Ki derived from the overall K.

&rarr; For **decryption**, use the ciphertext as
input to the algorithm, but use the subkeys Ki in
reverse order.

### Data Encryption Standard (DES)

![Data encryption standard - des](/images/secret-key-cryptography/des.png)

The algorithm itself is denoted as **DEA (Data Encryption Algorithm)**, which is a Feistel cipher with:

- 64-bit blocks
- 56-bit keys

#### Encryption

- **Key transformation**
  - the 56-bit key is transformed into 16 48-bit subkeys (one per round)
  - Actually, the function expects a 64-bit key as input. However, only 56 of these bits are ever; used; the other 8 bits can be used as parity bits or simply set arbitrarily.
- An initial permutation (IP)
- 16 identical "rounds" of operation where the data is confused and diffused with the key
- A final permutation (IP-1)

&rarr; **Avalanche effect**: a small change in either the plaintext or the
key produces a significant change in the ciphertext.

#### Decryption

It uses the same algorithm as encryption, except that the application of the subkeys is reversed.

#### Strengths of DES

- 56-bit keys make a brute-force attack impractical (but not impossible, with modern GPU-based HPC systems; for this reason, 3DES or AES with 128-bit keys are safer).
- No one has so far succeeded in discovering fatal weaknesses in the encryption/decryption algorithm.
- Robust to timing attacks, i.e., those in which information about the key or the plaintext is obtained by observing how long it takes a given implementation to perform decryptions on various ciphertexts.

### Double DES

- Given a plaintext P and two keys K1 and K2, ciphertext C is generated as C = E(K2,E(K1,P))
- Decryption requires that the keys be applied in reverse order: P = D(K1,D(K2,C))

However, there is a way to attack Double DES. The algorithm,
known as meet-in-the-middle attack, is based on the observation
that, if we have C = E(K2,E(K1,P)), then X = E(K1,P) = D(K2,C)

### Triple DES (3DES)

![Triple DES](/images/secret-key-cryptography/3des.png)

With three keys:

**Encryption**: C = E(K3,D(K2,E(K1,P)))
**Decryption**: P = D(K1,E(K2,D(K3,C)))

## Advanced Encryption Standard (AES)

AES (Rijndael block cipher, originally) is one of the most popular algorithms used in symmetric key cryptography.

&rarr; Its structure is quite complex.

### General Structure

![AES General Structure](/images/secret-key-cryptography/aes-general-structure.png)

- Plaintext block size: 128 bits.
- Block depicted as 4x4 matrix of bytes.
- Block copied to State array, which is modified at each stage of encryption or decryption.
- Key length: 128, 192, or 256 bits(AES-128, AES-192, AES-256 [recommended])
- The key is expanded into an array of words, each one being 4 bytes (44 words for the 128-bit key).

- The cipher consists of N rounds.
  - 10 rounds for 16-byte key
  - 12 rounds for 24-byte key
  - 14 rounds for 32-byte key
- First N-1 rounds: 4 transformations
  - SubBytes
  - ShiftRows
  - MixColumns
  - AddRoundKey
- Initial transformation: AddRoundKey
- N-th round: 3 transformations

### Detailed structure

![AES Detailed Structure](/images/secret-key-cryptography/aes-detailed-structure.png)

Unlike Feistel ciphers, AES processes the entire data block as a single
matrix during each round.

- **SubBytes**: ses an S-box to perform a byte-by-byte substitution of the block.
- **ShiftRows**: a simple permutation.
- **MixColumns**: substitution that makes use of arithmetic over GF(28).
- **AddRoundKey**: bitwise XOR of current block with a portion of the expanded key.

&rarr; Encryption and decription have the same simple structure, but the
_decryption algorithm is not identical to the encryption algorithm_. **Only AddRoundKey makes use of the key.**

- It is a form of Vernam cipher. The other stages provide:
  - confusion
  - diffusion
  - nonlinearity
- All four stages are easily reversible.
- At each horizontal point in the figure, **State** is the same for both encryption and decryption.

### Finite field arithmetic

![Finite field arithmetics](/images/secret-key-cryptography/finite-field-arithmetic.png)

A field is a set in which we can do addition, subtraction,
multiplication, and division without leaving the set.

- A **finite field** (or Galois field) is a field with a finite number of elements (the **order** of the field).

> A finite field with order m only exists if and only if m = pn, for some positive integer n and prime integer p.

The finite field with order pn is denoted as GF(pn), GF standing for
Galois field.

Its elements may be represented as polynomials of degree n-1 with
coefficients in {0,1,..,p-1}:

A(x) = an-1xn-1 + an-2xn-2 + … + a1x + a0

In the following, we consider GF(2n), thus the coefficients of the
polynomials are binary.

In GF(2n), addition is performed by taking the bitwise XOR of the
two n-bit strings of coefficients:

- A(x) = a(n-1)x(n-1) + a(n-2)x(n-2) + … + a(1)x + a0
- B(x) = b(n-1)x(n-1) + b(n-2)x(n-2) + … + b(1)x + b0

#### Irreducible polynomial

> A polynomial f(x) over a field GF is called irreducible if and only if f(x) cannot be expressed as a product of two polynomials, both over GF, and both of degree lower than that of f(x).

&rarr; Simply put, when the resulting polynomial does not belong to the finite field, we are looking for. We will use an irreducible polynomial p(x) to reduce the polynomial to get one belonging to the finite field.

Multiplication is performed modulo an **irreducible polynomial**:

C(x) = A(x).B(x) mod P(x)

> **AES** operates on 8-bit bytes.

All operations are performed in GF(2^8) with the irreducible polynomial p(x):

`m(x) = x8 + x4 + x3 + x + 1`

#### Inverse of a non-zero element

> A-1(x) can be calculated by means of the Extended Euclid Algorithm.

`A^-1(x) s.t. A^-1(x).A(x) mod P(x) = 1`

### SubBytes

![SubBytes in AES](/images/secret-key-cryptography/subbytes-aes.png)

The **forward substitute byte transformation** (SubBytes) is a simple table lookup. Each byte of `State` is mapped into a new byte.

- An S-BOX for the input (of N bits) can produce an out of M bits. (not necessary to be of equal size). However, AES uses 8-bits input to 8-bits output (8 x 8).
- S-BOX can be with key and key-less, where modern are mostly key-less. (similarly in AES).

#### Construction of the S-box

![S-box in subbytes transformation](/images/secret-key-cryptography/subbytes-sbox.png)

- Computed by means of the extended Euclidean algorithm. Has good nonlinearity properties, making the S-box resistant to known cryptanalytic attacks.

- Attention! Each element in the product vector is the bitwise XOR of products of elements of one row and one column. Also, the final addition is a bitwise XOR.

> Example: input={95} —> output={2A}

### InvSubBytes

The **inverse substitute byte transformation** (InvSubBytes) is a table lookup that makes use of the inverse S-box (IS-box).

> Example: input={2A} —> output={95}

**Important considerations**

- IS-box[S-box(a)] = a
- S-box(a) ≠ IS-box(a)

### ShiftRows

![ShiftRows transformation](/images/secret-key-cryptography/shiftrows.png)

The **forward shift row transformation** (ShiftRows) performs different circular shifts (on left direction) on the second, third and fourth row of **State**.

#### Rules of shifting rows

1. Row 1 remained same
2. 1 byte left-shift
3. 2 byte left-shift
4. 3 byte left-shift

### InvShiftRows

The inverse shift row transformation (InvShiftRows) performs the circular shifts in the opposite direction (on right) for each of the last three rows.

Since,

- the plaintext is copied to State in order to fill it column by column
- AddRoundKey operates on State column by column

> It follows that the shift row transformation is quite substantial, as it ensures that the 4 bytes of one column are spread out to four different columns.

### MixColumns

The **forward mix column transformation** (MixColumns) operates on each column individually. The transformation is defined by the following matrix multiplication **State**:

![MixColumsn on AES](/images/secret-key-cryptography/mixcolumns-aes.png)

`Result = Predefined matrix * Resultant State Array (by ShiftRows)`

- Each byte of a column is mapped into a new value that is a function of all four bytes in that column.
- Additions and multiplications are performed in GF(2^8).

### InvMixColumns

The **inverse mix column transformation** (InvMixColumns) is defined by the following matrix multiplication.

- Again, additions and multiplications are performed in GF(28).
- The coefficients of the MixColumns matrix are based on a linear code with maximal distance between code words, which ensures a good mixing among the bytes of each column.

### AddRoundKey

![AddRoundKey transformation](/images/secret-key-cryptography/addroundkey-aes.png)

In the **forward add round key transformation** (AddRoundKey), the 128 bits of State are bitwise XORed with the 128 bits of the round key.

- The **inverse add round key transformation** is identical to the forward one, because the XOR operation is its own inverse.

### AES Key Expansion

In AES-128, the key expansion algorithm takes as input the 128-bit (16-byte) key and produces a linear array of 44 words:

<!-- Glossary -->

[substitutions]: # "Substitution replaces units of plaintext with other symbols"
[transpositions]: # "Transposition rearranges the positions of those units without changing what they are"

**[&larr; Goto Home](../README.md)**
