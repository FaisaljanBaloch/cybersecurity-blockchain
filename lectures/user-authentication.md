# User Authentication

## Table of Contents

- [Four types of Authentication](#four-types-of-authentication)
- [NIST Authentication Model](#nist-authentication-model)
  - [Important components](#important-components)
  - [Simple example](#simple-example)
- [Lamport's One-Time Password (OTP)](#lamports-one-time-password-otp)
  - [How it works](#how-it-works)
- [Mutual authentication](#mutual-authentication)
  - [Main problem: Replay attack](#main-problem-replay-attack)
  - [Two solutions](#two-solutions)
- [Federated Identity Management](#federated-identity-management)
  - [Example (single sign on)](#example-single-sign-on)
  - [Generic identity management architecture](#generic-identity-management-architecture)
- [X.509 Proxy Certificates](#x509-proxy-certificates)

User authentication means verifying that someone is really who they claim to be.

There are two steps:

1. **Identification**: The user claims an identity, for example, entering a username.
2. **Authentication**: The system verifies that identity, for example, checking a password.

> Identification = Who are you? & Authentication = Prove it.

## Four types of Authentication

| Type               | Meaning            | Example                      |
| ------------------ | ------------------ | ---------------------------- |
| Knowledge          | Something you know | Password, PIN                |
| Possession         | Something you have | Smart card, security key     |
| Static biometrics  | Something you are  | Fingerprint, face            |
| Dynamic biometrics | Something you do   | Voice pattern, typing rhythm |

## NIST Authentication Model

The NIST model explains how users are registered and authenticated.

![nist auth model](/images/user-authentication/nist-auth-model.png)

### Important components

- **CSP (Credential Service Provider)**: Registers users and issues credentials.
- **Claimant**: The person trying to log in.
- **Verifier**: Checks the user's credentials.
- **Relying Party (RP)**: Decides whether the authenticated user can access a service.

### Simple example

1. You register with a university.
2. The university issues your credentials.
3. You enter your login details.
4. The verifier checks your identity.
5. The university system grants appropriate access.

> Authentication verifies identity; authorization determines permissions.

## Lamport's One-Time Password (OTP)

Lamport's method uses hash functions to generate one-time passwords.

![lamport's otp](/images/user-authentication/lamports-otp.png)

### How it works

1. The user starts with a secret value.
2. A hash function is applied repeatedly.
3. The server stores the final hash.
4. Each login uses the preceding value in the hash chain.
5. The server verifies it by hashing once.

> Lamport OTP = Hash chain + One-time passwords.

## Mutual authentication

Normal authentication verifies the user. **Mutual authentication** means both communicating parties verify each other.

### Main problem: Replay attack

A replay attack occurs when an attacker captures a valid authentication message and sends it again to impersonate someone.

### Two solutions

| Method    | How it works                                                    |
| --------- | --------------------------------------------------------------- |
| Timestamp | Checks whether the message is recent                            |
| Nonce     | Uses a random challenge that must be answered correctly         |

## Federated Identity Management

This allows users to access services across multiple organizations or systems using a shared identity framework.

### Example (single sign on)

**You log in using your university account**.

You may then access:
1. University email
2. Online learning platforms
3. Other university services

Without entering your password separately for every service.

**Single sign-on (SSO)**: enables a user to access all network resources after a single authentication.

### Generic identity management architecture

![generic idm architecture](/images/user-authentication/idm-architecture.png)

| Component | Purpose |
| --------- | ------- |
| Principal | User, device, or system with an identity |
| Identity Provider | Manages identity and authentication information |
| Attribute Service | Manages user attributes |
| Administrator | Assigns roles and permissions |
| Data Consumer | Uses identity information to provide services |

## X.509 Proxy Certificates

![x.509 proxy certificates](/images/user-authentication/x509-proxy-certs.png)

X.509 proxy certificates support two important functions:

1. **Single Sign-On**: Access services without repeatedly authenticating.

2. **Delegation**: Allow another service or entity to perform certain actions on your behalf.

**[&larr; Goto Home](../README.md)**
