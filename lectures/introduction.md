# Introduction

## Cybersecurity

**Cybersecurity** is the practice of defending computers, servers, mobile devices, electronic systems, networks, and data from malicious attacks.

## CIA Triad

Computer security is the protection afforded to an automated information system in order to attain the applicable objectives of preserving the **integrity**, **availability**, and **confidentiality** of information system resources (includes hardware, software, firmware, information/data, and telecommunications).

Other security objectives:

- authenticity
- accountability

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

*The property of being genuine and being able to be verified and trusted;* confidence in the validity of a transmission, a message, or message originator.

![alt text](/images/authenticity.png)

This means verifying that *users are who they say they are* and that *each input came from a trusted source.*

### Accountability

The security goal that generates the requirement for *actions of an entity to be traced uniquely to that entity.*

Because truly secure systems are not yet an achievable goal, we must be able to trace a security breach to a responsible party.

Systems must keep records of their activities to permit later forensic analysis to trace security breaches or to aid in transaction disputes.

## Challenges

1. Security requirements seem to be straightforward, but the mechanisms used to meet those requirements *can be quite complex.*

2. In developing a particular security mechanism or algorithm, one must always consider potential attacks on those security features.

3. Because of point 2, the procedures used to provide particular services are often *counterintuitive.*

4. Having designed various security mechanisms, it is necessary to decide where to use them.

5. Security mechanisms typically involve more than a particular algorithm or protocol.

6. The great advantage that the attacker has is that he or she need only to find a single weakness, while *the designer must find and eliminate all weaknesses to achieve perfect security.*

7. There is a natural tendency on the part of users and system managers to *perceive little benefit from security investment* until a security failure occurs.

8. Security requires *regular, even constant, monitoring*, and this is difficult in today’s short-term, overloaded environment.

9. Security is still too often an *afterthought* to be incorporated into a system after the design is complete rather than being an integral part of the design process.

10. Many users and even security administrators view strong security as an impediment to efficient and user-friendly operation of an information system or use of information.