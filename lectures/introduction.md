# Introduction

## Table of Contents

- [Cybersecurity](#cybersecurity)
- [CIA Triad](#cia-triad)
  - [Confidentiality](#confidentiality)
  - [Integrity](#integrity)
  - [Availability](#availability)
  - [Authenticity](#authenticity)
  - [Accountability](#accountability)
- [Challenges](#challenges)
- [OSI model vs TCP/IP model](#osi-model-vs-tcpip-model)
  - [OSI Architecture](#osi-architecture)
  - [Threat vs. Attacks](#threat-vs-attacks)
- [Security Attacks](#security-attacks)
  - [Passive attacks](#passive-attacks)
  - [Active Attacks](#active-attacks)
- [Security services](#security-services)
  - [Data integrity and message authentication](#data-integrity-and-message-authentication)
  - [Authorization and access control](#authorization-and-access-control)
  - [System integrity and availability](#system-integrity-and-availability)
  - [Accountability and non-repudiation](#accountability-and-non-repudiation)

## Cybersecurity

**Cybersecurity** is the practice of defending computers, servers, mobile devices, electronic systems, networks, and data from malicious attacks.

## CIA Triad

Computer security is the protection afforded to an automated information system in order to attain the applicable objectives of preserving the **integrity**, **availability**, and **confidentiality** of information system resources (includes hardware, software, firmware, information/data, and telecommunications).

Other security objectives:

- `authenticity`
- `accountability`

### Confidentiality

Preserving authorized restrictions on information access and disclosure, including means for protecting personal privacy and proprietary information. A loss of confidentiality is the unauthorized disclosure of information.

**Data confidentiality** assures that private or confidential information is not made available or disclosed to unauthorized individuals.

**Privacy** assures that individuals control or influence what information related to them may be collected and stored and by whom and to whom that information may be disclosed.

### Integrity

_Guarding against improper information modification or destruction_, including ensuring information non-repudiation and authenticity. A loss of integrity is the unauthorized modification or destruction of information.

**Data integrity** assures that information (both stored and in transmitted packets) and programs are changed only in a specified and authorized manner.

**System integrity** assures that a system performs its intended function in an unimpaired manner, free from deliberate or inadvertent unauthorized manipulation of the system.

### Availability

_Ensuring timely and reliable access to and use of information._ A loss of availability is the disruption of access to or use of information or an information system.

![alt text](/images/availability.png)

Availability assures that systems work promptly and service is not denied to authorized users.

### Authenticity

_The property of being genuine and being able to be verified and trusted;_ confidence in the validity of a transmission, a message, or message originator.

![alt text](/images/authenticity.png)

This means verifying that _users are who they say they are_ and that _each input came from a trusted source._

### Accountability

The security goal that generates the requirement for _actions of an entity to be traced uniquely to that entity._

Because truly secure systems are not yet an achievable goal, we must be able to trace a security breach to a responsible party.

Systems must keep records of their activities to permit later forensic analysis to trace security breaches or to aid in transaction disputes.

## Challenges

1. Security requirements seem to be straightforward, but the mechanisms used to meet those requirements _can be quite complex._

2. In developing a particular security mechanism or algorithm, one must always consider potential attacks on those security features.

3. Because of point 2, the procedures used to provide particular services are often _counterintuitive._

4. Having designed various security mechanisms, it is necessary to decide where to use them.

5. Security mechanisms typically involve more than a particular algorithm or protocol.

6. The great advantage that the attacker has is that he or she need only to find a single weakness, while _the designer must find and eliminate all weaknesses to achieve perfect security._

7. There is a natural tendency on the part of users and system managers to _perceive little benefit from security investment_ until a security failure occurs.

8. Security requires _regular, even constant, monitoring_, and this is difficult in today’s short-term, overloaded environment.

9. Security is still too often an _afterthought_ to be incorporated into a system after the design is complete rather than being an integral part of the design process.

10. Many users and even security administrators view strong security as an impediment to efficient and user-friendly operation of an information system or use of information.

## OSI model vs TCP/IP model

![alt text](/images/network-architecture.png)

### OSI Architecture

A standardized framework used to systematically apply security services and mechanisms across the seven layers of the OSI model.

**Security attack:** Any action that compromises the security of information owned by an organization.

**Security service:** A processing or communication service that enhances the security of the data processing systems and the information transfers of an organization. The services are intended to counter security attacks, and they make use of one or more security mechanisms to provide the service.

**Security mechanism:** A process (or a device incorporating such a process) that is designed to detect, prevent, or recover from a security attack.

### Threat vs. Attacks

#### Threat

A potential for violation of security, which exists when there is a
circumstance, capability, action, or event that could breach security
and cause harm. That is, **a threat is a possible danger that might
exploit a vulnerability.**

#### Attack

An assault on system security that derives from
an intelligent threat; that is, **an intelligent act
that is a deliberate attempt (especially in the
sense of a method or technique) to evade
security services and violate the security policy
of a system.**

## Security Attacks

### Passive attacks

They are very difficult to detect because they do not
involve any alteration of the data.

&rarr; Two types of passive attacks that an [eavesdropper][eavesdropper] may perform to attack `confidentiality`:

- **Interception (snooping)**: unauthorized monitoring, capturing, or accessing of data or communications to gather sensitive information without permission.

- **Traffic analysis**: the process of intercepting and examining patterns in communication—such as message timing, volume, frequency, and routing—to deduce information even when the actual message content is encrypted.

&rarr; Unlike direct snooping, which looks at what is being said, traffic analysis looks at how, when, and between whom communication happens.

&rarr; It is hard to detect such attacks. However, it is feasible to prevent the success of these attacks,
usually by means of encryption.

### Active Attacks

They involve some modification of the data stream or the creation of a false stream.

&rarr; Four types of `active attacks

- **Spoofing (attacks authenticity)**: An attack where a malicious actor disguises a communication, identity, or device to make it appear as though it comes from a trusted, legitimate source.

&rarr; used to deceive users or systems into granting access, transferring money, or revealing sensitive data.

- **Tampering (attacks integrity)**: the unauthorized, intentional modification, alteration, or destruction of data, software, or hardware to compromise its integrity or functionality.

&rarr; It changes what is actually there.

- **Replay/Reflection (attacks authenticity)**: a network attack where valid data transmission is maliciously captured and retransmitted. Either later to the same target (replay) or immediately back to the sender (reflection), to trick a system into repeating an action or granting unauthorized access.

#### Examples

- `Replay`: An attacker intercepts a valid message (such as a $500 bank transfer request) and sends it again later to duplicate the action or bypass authentication.

- `Reflection`: The attacker intercepts a verification challenge from Target A, opens a second connection to Target A, and bounces the exact same challenge back to trick Target A into generating the valid answer for the attacker.

- **Denial of service (attacks availability)**: An active attack to make a machine, network, or service unavailable to its intended users by overwhelming it with traffic or exploiting vulnerabilities to crash it.

## Security services

A security service is a processing or communication service that is
provided by a system to give a specific kind of protection to
system resources. Security services implement security policies
and are implemented by security mechanisms.

&rarr; These security services meet all the CIA triad + autenticity +
accountability objectives.

- **Confidentiality**: This security service protects data against unauthorized disclosure. Information is not made available to unauthorized entities.
  - For data, data confidentiality.
  - For entities involved in the communication, `anonymity`.

### Data integrity and message authentication

- **Data Integrity**: the property that data has not been changed,
  destroyed, or lost in an unauthorized or accidental manner. It protects against unauthorized changes to data by ensuring that changes to data are detectable.
  - in general it can only detect a change.

- **Data origin authentication**: provides for the corroboration of the
  source of a data unit. This service verifies the identity of a system
  entity that is claimed to be the original source of received data.
  Usually provided with data integrity.

- **Message authentication**: the ensemble of data integrity and data origin authentication.

- **Peer entity authentication (identity)**: It provides for the corroboration of the identity of a peer entity in an association. Two entities are considered peers if they implement to same
  protocol in different systems.
  - Peer entity authentication is provided for use at the establishment of a connection, or at times during the data transfer phase of a connection.

### Authorization and access control

- **Authorization**: the process of giving permission to access a
  resource or system (defining access rights/privileges). It is about
  defining access policies.

- **Access control**: the ability to limit and control the access to a
  system (protection of system resources against unauthorized
  access). It is about putting access policies to work.

### System integrity and availability

- **System integrity**: the quality that a system has when it can
  perform its intended function. Achieved by protecting system
  resources against unauthorized change, loss, or destruction.

- **Availability**: the property of a system or a system resource
  being accessible and usable upon demand by an authorized
  system entity, according to performance specifications for the
  system (i.e., a system is available if it provides services according
  to the system design whenever users request them).

### Accountability and non-repudiation

- **Accountability**: the property of a system or system resource
  that ensures that the actions of an entity may be traced uniquely to
  that entity.

- **Audit**: a service that records information needed to establish
  accountability.

- **Non-repudiation**: It provides protection against false denial of an
  action and prevents either sender or receiver from denying a
  transmitted message.

  &rarr; when a message is sent, the receiver can prove that the
  alleged sender in fact sent the message (proof of origin).

  &rarr; Similarly, when a message is received, the sender can prove that

  the alleged receiver in fact received the message (proof of receipt).

<!-- Glossary -->

[eavesdropper]: # "someone who secretly listens to a private conversation without the speakers' knowledge or consent. Also referred as man-in-the-middle."
