---
title: Computer System Security
teacher: Muleta Taye
e-mail: muleta.taye@aastu.edu.et
---
 (G) - means it is from `getinet's` PPT and wasn't on `Muleta's` 
# CH 1: Introduction
**System** is a conceptual framework to interrelate elements.
- a set of interrelated elements that operate collectively to accomplish some common purpose or goal.
- Systems can be:
	1. **abstract**: orderly arrangement of interdependent *ideas or constructs*.
	2. **physical**: an arrangement of physically existed entity. e.g. a computer system

**Security** - measures and controls that ensure confidentiality, integrity, and availability of information system assets.
- ”is the protection as well as maintenance of the **level of acceptable risk**”
- The goal of security is not to *eliminate all threats*, but to reduce risk to acceptable levels.

**Terminologies** 
- *Computer Security*: focus on ensuring the availability and correct operation of a computer system without concern for the information stored or processed by the computer.
- *Information Security*: is concerned with the *confidentiality*, *integrity* and *availability* of data regardless of the form the data may take: electronic, print, or other forms.
	- about protecting data attributes., Preventing unauthorized access or modification.
- *Information assurance*: assuring information and managing risks related to its use, processing, storage, and transmission of information or data and the systems and processes used for those purposes. - building trust and managing risk. (Managing the lifecycle of information)
- *Network Security*: protecting the Communication Infrastructure.
- *Data Security*: protection of data as a stored asset, 1. Where is it stored? 2. Who uses it? 2. How is it protected?
- *Application Security*: protecting software applications and systems against vulnerabilities and malicious attacks.
- *Endpoint Security*: protect individual devices
- *Security Incident Response*: developing and implementing procedures to handle security incidents.
- *Security Awareness and Training* 

**Risk** is anything that may *damage* your computing *assets* without your knowledge or consent.
- Or potential security threat to exploit a vulnerability - MAY CAUSE A SERIOUS PROBLEM -Expectation of loss.
*Causes:* 
1. *Trust* - It is the likelihood that people or systems will act the way you expect them to act.
	- in computer sec. - ”the level of confidence that we have in a computer system or its components to behave as expected”
	- Trust may be
	1. Most Trusted: internal servers, domain controllers, and storage devices attached to the network.
	2. Less trusted (not most trusted)
		- include internal users and remote, authenticated users.
		- why are users less trusted? There are a minority that abuses their privileges.
	3. Least trusted (un-trusted):
		- Internet servers and remote, unauthenticated users.

2. *Weaknesses and Vulnerabilities*	 - Any flaws or gaps in a system’s security that could be exploited by attackers.
	- *External Weakness* → malware, spyware, hackers, crackers, and script kiddies.
	- *Internal Weakness* → not all attacks come from outside. e.g. Authenticated Users, Unauthorized Programs, Un-patched Software
	- *Vulnerabilities* 

**The Fundamental Components of Risk** - To manage risk, we must first understand its building blocks:
- *Asset*: Something of value that needs protection.
	- Examples: Customer data, intellectual property, financial records, server availability, company reputation.
- *Threat*: Any potential event or action that could cause harm to an asset.
	- Examples: A hacker, malware, a disgruntled employee, a natural disaster.
- *Vulnerability*: A weakness or gap in our defenses that a threat could exploit.
	- Examples: Unpatched software, a weak password, a misconfigured firewall, a lack of employee training.

**Managing risk** 
We manage risk by implementing *Security Controls* - measures taken to reduce risk.
Controls are categorized by function: 
- **Preventive**: Designed to stop an incident from occurring. 
	- Example: A firewall, access control passwords. 
- **Detective**: Designed to identify and alert during an incident. 
	- Example: An intrusion detection system (IDS), security cameras. 
- **Corrective**: Designed to recover from and fix the damage after an incident. 
	- Example: Data backups, incident response procedures.

**Achieving an Acceptable Level of Risk** 
- *Risk Mitigation* is the process of selecting and implementing controls to reduce risk.
- We should balance cost of a control against the potential impact of a loss.
- The outcome of that is *Residual Risk*, risk that remains after controls are applied.
**Security** is this ongoing cycle of risk management.
The cycle:
1. Identify Assets and Risks
2. Implement controls
3. Monitor and Review
4. Adapt and Improve

### Risks Involved in Computing (G)
A primary risk to computing is **Malware** - any program designed to harm, exploit, or perform unauthorized actions on a computer system.
What malwares do:
- Gain unauthorized access to a system
- Steal, delete or encrypt sensitive data
- Disrupt normal operations
- Use our system as a tool to attack others.

Types of Malware:
##### Virus
A piece of self-replicating code that attaches itself to a legitimate host program or file.
- *Propagation* - inserts itself into healthy executables.
- *Payload* - the malicious payload activates upon execution, which can delete & corrupt files or display messages.

**Lifecycle of a virus** 
1. Infection - of a host program.
2. Execution - of the new infected program by the user.
3. Replication - virus finds new target files and infects them.
4. Payload - the virus executes its malicious function (e.g. Data deletion)
5. Continuation - the original host program runs normally.

##### Worm
A standalone, self -replicating malware that actively spreads across a network by itself.
- *Autonomous propagation* - doesn't need to attach itself to a host program, instead it exploits vulnerabilities in OSs and apps to spread automatically.
- *Payload* - for data deletion, installing backdoors, or creating botnets.

**Lifecycle of a Worm** 
- Probing - scans network for vulnerable target systems.
- Exploitation - exploits the found vulnerability(security flaw) to copy itself to the target.
- Replication - the new copy runs and begins the cycle again with probing.
- Payload - activates its malicious function. e.g. data theft, launch DDoS attacks.

##### Trojan Horse
A malicious software disguised as a legitimate software, tricking users into installing it.
- *Social engineering* - relies on user deception and not technical exploit to gain access.
- *No self-replication* 
- *Privilege Exploitation* - exploits the user's privilege to perform malicious actions.

**Lifecycle of a Trojan Horse** 
1. Delivery and Entry - Masquerades as a useful program, via email, download or USB.
2. Execution & activation - the program appears to function normally
3. Payload - creates a backdoor for remote access to steal sensitive data.

##### More Malware Types
- **Ransomware**: Encrypts victims files and demands a ransom for decryption key. - Threat: Denial of data access and financial extortion. 
- **Spyware**: secretly monitors user activity (keystrokes, browsing history etc..) - Threat: privacy invasion, credential theft.
- **Logic Bomb** - Dormant code that activates only when specific conditions are met (e.g. A specific date) - Threat: sudden data destruction
- **Hoax**: a deceptive message that relies on social engineering to trick trick users into performing unnecessary or harmful actions. Threat: time wasted, unnecessary panic, mislead users to disable legitimate security controls.

### Security Objectives/ Goals
Responsibility of Security professionals is Protecting their environments as effectively as possible.

**CIA** 
1. *Confidentiality*: Ensure that no data is disclosed intentionally or unintentionally to an unauthorized entity.
	- Covers two related concepts 
		- *Data confidentiality* - Assures that private or confidential information is not made available or disclosed to unauthorized individuals.
		- *Privacy* - its a way of controlling individual information.
	- Methods to ensure confidentiality: Encryption, authentication, access control through authorization.

2. *Integrity*: Ensure that data is not modified by an unauthorized personnel.
	- The data remains consistent, both internally and externally.
	- overs two related concepts:
		- *Data integrity*: Assures that information and programs are changed only in a specified and authorized manner.
		- *System integrity*: Assures that a system performs as intended in an unimpaired manner, free from deliberate or inadvertent unauthorized manipulation of the system.
	- Methods to ensure data integrity: hashing, validation checks, consistency checks, access control.

3. *Availability*: Assures that systems work promptly and service is not denied to authorized users.
	- Methods to ensure availability: Redundancy, backups, increased resiliency, maintenance, recovery plans.
	- ***Principles*** for high availability systems:
		- No single point of failure
		- Provide for reliable crossover (or failover) switch
		- Detect failures as they occur
	
			additionally no.4
4. *Non-Repudiation*: To ensure that the sender cannot deny having created and sent the message (typically achieved via mechanisms like digital signatures).

*Contradicting Goals (Opposite of CIA)* 
- Disclosure,
- Alteration, and
- Denial

### Protecting Data in All Its States (G)
Security must be applied wherever data exists. 
- **Data at Rest** 
	- Where?: DB, data warehouse, file servers, drives, mobile devices
	- Threats?: theft of physical devices, unauthorized network access, malware
	- Protection: full-disk encryption(e.g. BitLocker), File encryption, Strict access control list, physical security.

- **Data in Transit** 
	- Where?: web(HTTP/S), email(SMTP, IMAP), file transfer(FTP, SFTP), VPN, API calls
	- Threats?: Eavesdropping, Man-in-the-Middle attack, session hijacking (taking over a user's authenticated session)
	- Protection: TLS for Web, VPNs over public networks, secure protocols like SFTP & SSH, digital certificates(used by TLS to authenticate the identity of a website).

- **Data in Process** 
	- Where?: RAM, CPU register & cache
	- Why it is critical?: data is decrypted and its most raw form. This is where sensitive operations like password verification and credit card processing happen.
	- Threats?: Memory scraping Malware, buffer overflow attacks, other process interfering with the memory of another.
	- Protection?: Secure coding practices(input validation, bound checks), Operating system memory management(Address Space Layout Randomization (ASLR) and Data Execution Prevention (DEP)), Access control, confidential computing(emerging tech that encrypts data even when being processed)

**Terminologies** 
- *Adversary* (threat agent) - An entity that attacks, or is a threat to, a system.
- *Attack*: Any kind of malicious activity that attempts to collect, disrupt, deny, degrade, or destroy information system resources or the information itself.
	- 2 kind - *Active attack*  &  *Passive attack* 
	- Based on the Origin - Inside attack &  Outside attack
- *Countermeasure* - An action, device, procedure, or technique that reduces a threat, a vulnerability, or an attack. (before an attack)
- *Risk* - An expectation of loss expressed as the probability that a particular threat will exploit a particular vulnerability with a particular harmful result.
- *Security Policy* - A set of rules and practices that specify how a system or org provides security services to protect sensitive and critical system resources.
- *System Resource* - Any Computing infrastructure/Assets. 
- *Threat* - A potential aspects for violation of security.
- *Vulnerability* - Flaw or weakness in a system’s design, implementation, or operation and management that could be exploited to violate the system’s security policy.
- *Exploit*: The specific technique, tool, or action used to take advantage of a vulnerability.

# CH 2: Threats and Responses
### Threats
**Threat** is a potential violation of security in computing infrastructure OR
- anything that has the potential to disrupt/disturb or do harm to an organization.
- A Threat represents a potential security harm to an asset

There are three major types of threats:
- *Natural threats*: acts of nature that can be unpredictable in terms of onset, duration and impact.
- *Intentional*: deliberately to Compromise the entire computing system. (e.g. Crackers)
- *Unintentional*: Accidental or Unintended, oftentimes be attributed to human error.

There are three major types of threats: (`Getnet's` but also includes the above)
1. **Man-made Threats** 
	- *Motivated Attackers*: Hackers, terrorists, corporate spies.
	- *Unmotivated Causes*: Employee errors, accidental data deletions.
	- *Physical & Social*: Strikes, riots, vandalism, fires, theft.
2. **Natural Threats** 
	- *Meteorological*: Hurricanes, tornadoes, floods.
	- *Geological*: Earthquakes, landslides, tsunamis.
	- *Other*: Wildfires, widespread power outages.
3. **Technical Threats** 
	- *System Failures*: Hardware malfunction, device failure, software bugs.
	- *Service Outages*: Power failure, device failure, loss of internet connectivity.

**The Threat Relationship Diagram** 
1. **Assets** ← *Protected by* → **Security Controls**
	↓
2. **Vulnerabilities** ← *Exploited by* → **Threats**
	↓
3. **Threat Actors** ← *Use* → **Attack Vectors**
	↓
4. **Security Incidents** → *Cause* → **Impact**

**Threat Intent and Capability Matrix**

| | Low Intent | High Intent |
| --- | --- | --- |
| **High Capability** | Security Researchers, Ethical Hackers, IT Administrators | Advanced Persistent Threats (APTs), Nation-State Actors, Organized Cybercrime |
| **Low Capability** | Accidental Insiders, General Public, Unskilled Attackers | Script Kiddies, Disgruntled Employees, Hacktivists |

**Threat Agents** 
- Employee - can be overlooked, but have greater access than anyone trying to break from outside. They are 'internal threats.
- Spying(corporate espionage) - spies employed in espionage to obtain information(intellectual property) about competitors.
- Hacker: based on intent and skill level:-
	- Script Kiddies: low capability but high intent, motivated by notoriety, fun etc.
	- Cybercriminals: medium to high capability and high intent, financially motivated.
	- Hacktivists: variable capability but high intent, political or ideological motivation (e.g. DDoS attacks to protest company policies.)


RFC 4949, describes four diﬀerent type of threats
1. ***Unauthorized disclosure*** - an intruder gains access to data for which they are not authorized.
	- is a confidentiality threat.
	- Attacks:
		- *Exposure* - sensitive data released to unauthorized entity.
		- *Interception* - unauthorized entity directly accesses sensitive data in communication channels.
		- *Inference* - an unauthorized entity indirectly accessing sensitive data by reasoning from characteristics or by-product of communications.
		- *Intrusion* - an authorized entity circumvents system's security protections.

2. ***Deception*** - results in an authorized entity receiving false data and believing it to be true.
	- Attacks as a result of deception
		- *Falsiﬁcation*: False data deceive an authorized entity.
		- *Repudiation*: An entity deceives another by falsely denying responsibility for an act.
		- *Masquerade*: An unauthorized entity gains access to a system or performs a malicious act by posing as an authorized entity.

3. ***Disruption*** - A circumstance that interrupts or prevents the correct operation of system services and functions.
	- Attacks:
		- *Incapacitation*: Prevents or interrupts system operation by disabling a system component.
		- *Corruption*: Undesirably alters system operation by adversely modifying system functions or data.
		- *Obstruction*: interrupts delivery of system services by hindering system.

4. *Usurpation* - is a threat to system integrity.
	- Attacks:
		- *Misappropriation*: An entity assumes unauthorized logical or physical control of a system resource. (ownership of resource)
		- *Misuse*: occur by means of either malicious logic or a hacker that has gained unauthorized access to a system. (use of resource)


#### TOP CYBER THREATS
1. **Malware**
	1. *Ransomware*: is malware designed to use encryption to force the target of the attack to pay a ransom demand.
		- it encrypts the User’s ﬁles and demands payment in exchange for the decryption key.
	2. *Crypto miners*: Malware that uses the victim’s machine to mine cryptocurrency and make a proﬁt for the attacker
	3.  *Mobile Malware*: Malware targeting mobile devices, including malicious applications and attacks exploiting SMS and social media apps.
	 4. *Info-stealers*: Malware that collects sensitive information from an infected computer and sends it to the malware operator.
	 5. *Banking Trojans*: Malware that speciﬁcally targets ﬁnancial information.

2. **Phishing** 
	- Trick a user into clicking on a malicious link, to locate and exploit a vulnerability.
	- Stealing Conﬁdential Information, Harvesting Login Information, Impersonating
	- Types: Regular phishing, Spear phishing, Smishing and vishing, Whaling

3. **Man-in-the-Middle(MitM)**: is a general term for when a intruders positions themselves in a conversation between a user and an application.
	- To either to eavesdrop or to impersonate one of the parties.

4. **Cyber Vandalism**: Involves editing online content in a malicious manner.
	- It involves adding or removing or modifying content which is oﬀensive or is in bad taste!

5. **Web Jacking**: Attackers create a fake website and when the website opens it will direct it to another website and harm the user’s system. OR
	- is the forceful control of a web server through gaining access and control over the website.

6. **Password Attack**: Any attempt to obtain or decrypt user’s password for illegal access.
	1. Brute-Force-Attacks
	2. Dictionary Attacks
	3. Key-Logger Attacks

**MORE** 
- Denial of Services: such attacks are designed to deny access to critical services. How?
	- By exploiting a vulnerability in an application or by ﬂooding a system with more data or requests than it is able to manage.
- Eavesdropping
- SQL injection
- DNS Tunneling
- DNS Spooﬁng
- Cyber Terrorism
- Cyber Contraband
- Cyber Trespass

### Attacks
**Attack** is a threat that is being carried out.
- if successful it leads to an undesirable violation of security.

2 Flavors:
1. *Active attack*: attempt to alter system resource or affect their operations
2. *Passive attack*: attempt to learn or make use of information from the system.

2 types based on the origin of the attack
1. *Inside attack*: Initiated by an entity inside the security perimeter (an “insider”).
	- The insider is authorized to access system resources but uses them in a way not approved by those who granted the authorization.
2. *Outside attack*: Initiated from outside the perimeter, by an unauthorized or illegitimate user of the system (an “outsider”).

#### Attack Vectors (G)
An attack vector is the path or method a threat actor uses to breach a system.
Three Primary Categories: with their common examples:
- **Network-Based** - target network protocols, services and infrastructure.
	- Eavesdropping(passive listening), 
	- DNS Spoofing/ poisoning(redirecting traffic to malicious sites), 
	- DDoS attack - overwhelming a service with traffic to take it down
	- Man-in-the-middle attack(relaying and altering communication).

- **Software-Based** - targets vulnerabilities in applications, OS or firmware.
	- SQL Injection, 
	- XSS - injecting malicious script into pages viewed by others.
	- Buffer Overflow - overwriting memory to execute arbitrary code.
	- Zero-Day Exploits - vulnerabilities unknown to the vendor.

- **Human-Based** (Social engineering) - manipulate people into breaking security procedures
	- Phishing: deceptive emails/ messages tricking users into revealing credentials.
	- Pretexting: creating a fabricated scenario to obtain information.
	- Baiting: Offering something enticing (e.g. A free USB drive) that contains malware.
	- Tailgating: unauthorized physical entry by following an employee.

#### Attack Examples (G)
- **DoS and Distributed Denial of Service (DDoS) attacks** - impact availability by flooding the target system with traffic or requests by exploiting a system or software flaw.
	- Can choose to overload CPU, disk, subsystem, memory or network(most common)
- **Ping Flood** - attacker sends ICMP packets at an overwhelming rate, consuming targets incoming network bandwidth.
	- *Bandwidth asymmetry*: the attacker must be able to generate more traffic than the target can handle.
	- Leverages ICMP (Internet Control Message Protocol) Type 8 - Echo Request.
		- No session required (stateless)
		- Typically uses large packet sizes (up to 65,535 bytes) to maximize bandwidth usage
- Modern variations of Ping Flood:
	- ICMP Flood with IP spoofing - mask IP to complicate mitigation.
	- Fragmented Ping Flood: uses packet fragmentation to evade detection.
	- Distributed Ping Flood - like DDoS
- Vulnerable elements of Ping Flood: NICs, router and firewall capacity, OS's network stack implementation, Internet uplink bandwidth capacity.
- **Smurf** - is a form of `DRDoS` that spoofs address in ICMP packets.
	- Requires an attacker system an amplification network and a victim system/network.
	- ICMP packet is sent to the amp/broadcast network, -> the packets spoof the source address to be the targets. -> The amp network sends the packets to the target.
	- Single ICMP request -> N Host responses, `1:N` 
- **SYN Flood** - exploits the TCP three-way handshake:
	- Normal TCP three-way handshake steps:
		- SYN -> Client initiates the connection
		- SYN-ACK <- server acknowledges and reserves resources(namely a TCP Control Block (TCB, ~1KB) and an entry in the SYN queue)
		- ACK -> client confirms, establishes connection
	- Critical system resources targeted:
		- TCP control blocks(TCB) - kernel memory structures tracking connection state
		- SYN Queue (or SYN_RECV queue) - limited buffer for half-open connections.
		- Network stack resources - socket buffers and protocol blocks.
	- Typical server limits:
		- SYN queue size: 128-1024 connections
		- TCB Memory: ~1KB per half-open connection
		- Timeout period: 30-120 seconds per pending connections
- **LAND** - is a type of attack where the attacker floods the victims system with packets that have forged headers.
	- Packets have the same source and destination address(the victim's)
	- The victim system has no procedure to deal with these packets
	- The victim system holds the more and more packets in ram until it is unable to process legitimate requests.
- **Man-in-the-middle** - intercept information passing between two communication partners.
	- Attacker inserts himself into the communication flow between the client and server. 
	- The client is fooled into authenticating to the attacker.
	- Technical attack phases:
		1. Interception phase
			- APR spoofing: poison APR table to redirect traffic
			- DNS spoofing: poison DNS resolution to redirect to malicious servers
			- IP spoofing: manipulating routing tables to redirect traffic flows
		2. Decryption Phase (If communication is encrypted)
			- SSL Stripping: downgrading HTTPS to HTTP
			- Certificate spoofing: creating fake SSL certificates
			- Session hijacking: stealing active session cookies/tokens
		3. Manipulation Phase
			- Packet injection: inserting malicious data into steam
			- Data modification: altering content in real time
			- Replay attacks: capturing and retransmitting valid data (passive listening)
- TCP/IP (session) hijacking - an extension of man-in-the-middle attacks where the attacker steals an open and active communication session from a legitimate user.
	- Attacker takes over the session and cuts off the original source.
	- The TCP/IP session is maintained so that the attacker is able to insert alternate packets into the communication system.
	- Attack Methodology:
		1. Blind session hijacking - attacker can not see server responses, - predicts sequence numbers and injects commands. TOOLS: Hunt, Juggernaut
		2. Man-in-the-middle session Hijacking: - attacker positioned between server and client. Can observe both side of communication. Tools: Ettercap, Cain & Abel
		3. RST Hijacking: sends forged RST(reset) packet to terminate legitimate session and the attacker establishes a new session during disruption.
- HTTP (session) hijacking: stealing or manipulating a user's unauthorized access to web applications.
	- Common Session ID Locations:
		- Cookies
		- URL params
		- Hidden Form Fields
		- Local Storage (JS accessible)
	- Primary attack vectors: 
		- Session ID interception: - network Eavesdropping, packet sniffing, MITM attacks
		- Client-Side attacks: - XSS, Malware, Browser vulnerabilities.

### Responses
**Countermeasure** - an action or method, applied to prevent or reduce potential threats to assets.
- devised to prevent a particular type of attack from succeeding.

When prevention is *not possible* or down, the goal must be to detect the attack then recover from the eﬀects of the attack.

A countermeasure may itself introduce new vulnerabilities.
- In any case, residual vulnerabilities may remain after the imposition of countermeasures.

**Attack Surface** - is the number of all possible points, or attack vectors, where an unauthorized user can access a system and extract data.
- e.g. open ports, services available on the inside of a firewall, snippets of code systematically processing incoming data, interfaces, forms, an employee with access to sensitive info.
- an attack surface may be 
	- *Digital* - any computing asset (i.e. HW and SW) that connects to an org's network. e.g. code, ports, servers, websites.
	- *Physical* - any endpoint device an attacker can gain access to. e.g.  a computer, HDD, phones.

**Attack surface analysis** - measure scale and severity of threats.
- Why we do it:
	- Identify weak points
	- Think of how to make the attack surface small
	- Provide guidance for testing, refactoring, maintenance.

What Components to Secure? any resource that makes computer system.
1. *Hardware* - threat to availability.
2. *Software* - OS, utilities and programs. - careful configuration and modification (virus and worms can be integrated into a change).
3. *Data* - secrecy(confidentiality), availability and integrity (CIA)
4. *Communication lines* 
5. *Network* 

Countermeasures seen as security functional requirements:
1. Access Control
2. Awareness and Training
3. Audit and Accountability
4. Certiﬁcation, Accreditation, and Security Assessments
5. Conﬁguration Management
6. Contingency Planning
7. Identiﬁcation and Authentication
8. Incident Report
9. Maintenance
10. Media Protection
11. Physical and Environmental Protection
12. Planning
13. Personnel Security
14. Risk Assessment
15. Systems and Services Acquisition
16. System and Communications Protection

### Network security
Network admins have to make the following determinations:
- Who will have access to data?
- What resources will users have access to?
- When will users access resources?

Attacks in network are two
1. **Passive attacks**: goal of the attacker is to obtain information that is being transmitted.
	- *Release of message contents*: opponent learns contents of sensitive transmissions.
	- *Traﬃc analysis* - passive attack is subtle because usually the message is Encrypted. 
		- Intruders could determine the location and identity of communicating hosts and could observe the frequency and length of messages being exchange.
	- Diﬃcult to detect

2. **Active attacks**: involve modiﬁcation of data stream or creation of false data:
	- Subdivided into four categories:
		1. *Masquerade*: when one entity pretends to be another.
		2. *Replay*: passive capture of data and subsequent retransmission.
		3. *Modiﬁcation*: a legitimate message is altered, delayed or reordered.
		4. *DoS*: prevents or inhibits the normal use or management of communications facilities, or the disruption of an entire network.

# CH 3: Cryptography
**Cryptography** - is the science of writing or reading a coded message.
- it is the basic building block on which security principles such as the **CIA** are built on.
- coined from two terms - Crypto (Secret) & `Graphia` (Writing)

- The goal: to achieve security goals: CIA + Non-Repudiation (The 4 security goals)

**Cryptography Concepts** 
- Plaintext Message (P) - message before put into a coded form.
- Cyphertext Message (C) - message after encrypted with cryptographic algorithms.
- Enciphering (Encryption) - P -> C
- Deciphering (Decrypting) - C -> P

**Basic components of Cryptography** 
1. Encryption algorithm → `E(p)` 
2. Decryption algorithm → `D(c)` 
3. Secret key → `K` 

**Keys**
- With modern technology, security of encryption lies in the secrecy of the keys, not the algorithm. Two terms that are used to describe keys are:
	- *Key length* - Also called the key size, this is measured in bits. 
	- *Keyspace* - The number of possibilities that can be generated by a specific key length. For example, a key length of $n$ bits results in $2^n$ possible keys.
- As key length increases, the keyspace increases exponentially.

### Cryptography Vs Cryptanalysis
**Cryptography** - The art and science of creating codes to secure private communication. 
- It focuses on developing and using techniques to protect information from unauthorized access.

**Cryptanalysis** is the flip side of cryptography. It is the science of cracking codes, decoding secrets, and in general, breaking cryptographic protocols.
- We use cryptanalysis to find and correct any weaknesses.
- The various techniques in cryptanalysis that attempt to compromise cryptosystems are called *attacks*.

2 general approaches to attacking 
1. **Cryptanalysis**: rely on
	- The nature of the algorithm
	- Some Knowledge of the general characteristics of the plaintext or 
	- Sample plaintext-ciphertext pairs.

2. **Brute-force attack** 
	- Trial-and-Error Approach - trying every possible key on a piece of ciphertext until an intelligible translation into plaintext is obtained.

**Cryptanalytic attack models** 

| Attack model      | Known to Cryptanalyst (in all cases encryption algorithm is known)                                                                                                                                                                                                                        |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Ciphertext only   | Ciphertext of several encrypted messages but no knowledge of the underlying plaintext. (Find the plain text by exploiting statistical patterns (frequency analysis, etc.))                                                                                                                |
| Known plaintext   | Ciphertext of several messages and knows some pairs of the plaintext and its corresponding ciphertext. (e.g. We know the just the header of an encrypted document)                                                                                                                        |
| Chosen plaintext  | Plaintext message chosen by cryptanalyst, together with its corresponding generated ciphertext, (we choose inputs that expose the cipher's internal structure (e.g. related keys, differential patterns, bits flipped in a block), deduce the key or distinguish the cipher from random.) |
| Chosen ciphertext | Ciphertext chosen by cryptanalyst, together with its corresponding decrypted plaintext, (by observing how decryption behaves (e.g. error messages, padding behavior), leak the key or decrypt a target ciphertext. `Padding oracle` attacks are the textbook example.)                    |
| Chosen text       | Plaintext message chosen by cryptanalyst, together with its corresponding generated ciphertext, plus ciphertext chosen by cryptanalyst together with its corresponding decrypted plaintext; same as the 2 above but more powerful.                                                        |

In Cryptanalysis, several techniques can be used to deduce the algorithm:
- *Attempt to recognize patterns* in encrypted messages, to be able to break subsequent ones by applying a straightforward decryption algorithm.
- *Attempt to infer some meaning* without even breaking the encryption, such as noticing an unusual frequency of communication or determining something by whether the communication was short or long.
- *Attempt to deduce the key*, in order to break subsequent messages easily.
- *Attempt to find weaknesses* in the implementation or environment of use of encryption.
- *Attempt to find general weaknesses* in an encryption algorithm, without necessarily having intercepted any messages.

#### Levels of Security
1. **Unconditionally Secured**: refers to a Cryptographic scheme that remains secure even when an attacker has unlimited computational power or resources.
	-  Mathematically proven security 
	- No amount of computing resources can break it
	- Example: One-Time Pad 
		- Requirements for security: 
			- Truly random key 
			- Key length $\geq$ message length 
			- Key used only once 
		- Result: Mathematically unbreakable
		- While perfectly secure, the OTP is highly impractical for modern use. 
			- *Key Distribution*: The key must be securely shared in advance, Sending a 1GB file requires a 1GB key 
			- *Key Management*: You must never, ever reuse a key. 
			- *True Randomness*: Generating truly random keys on the scale required is very difficult.

2. **Computationally Secure**: secure against practical attacks with current computational resources.
	- The cost of breaking the cipher exceeds the value of the encrypted information. 
	- The time required to break the cipher exceeds the useful lifetime of the information.
	- Security measured by the time/cost required to break it
	- e.g. modern cryptographic algorithms, such as RSA, AES, and ECC (Elliptic Curve Cryptography), are computationally secure.

#### History of Cryptography
**Oldest system** - as back as 1900 B.C - Egypt
- early Indian texts such as Kuma Sutra used ciphers - simple alphabetic substitution.
	- First letter is placed at the end of the word and is followed by the sound ”ay”. 
	- Ex: ”try it” (`rytay tiay`)
- Julius Caesar used a simple method of authentication in government communications called the ”*Caesar Cipher*" - shifted each letter two places further.

**Crypto Machines** - are machines used for automatic encryption using a composition of mixed alphabet substitution often performed by rotors.
- Thomas Jefferson invented a wheel cipher in the 1790s, used in WWII with slight modification.
- In 1844 the development of cryptography was dramatically by the invention of the telegraph.
- Germans in WWII used the Enigma machine, w/c was broken by a British cryptoanalysis group.

#### Cryptography Operations
Cryptographic algorithms rely upon two basic operations to obscure plaintext messages.
1. **Confusion** - devised to increase the vagueness of the cipher text.
	- Goal: make the relationship between the key and the ciphertext as tangled and complex as possible.
	- Each ciphertext bit should depend on many key bits in a complicated, non-linear way.
	- hides the relationship between ciphertext statistics and the key value.
2. **Diffusion** - invented to increase the redundancy of the plain text to obscure the statistical structure of the plaintext to prevent attempts to deduce the key.
	- achieved by spreading out the individual plaintext digit over many cipher text digits.
	- In other words, one bit of plaintext should affect a large portion of the ciphertext.

Why do we use these? 
- For building secure cipher
- Prevent the encryption key from being guessed 
- Preventing the original message from being guessed

###  Codes vs Ciphers
Cryptography is split into two ways of changing the message systematically!
- Code = words/phrases via codebook (semantic);
- Cipher = characters/bits via algorithm + key (syntactic). Modern crypto uses ciphers.

| Aspect              | Code                                                                            | Cipher                                                      |
| ------------------- | ------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| Level of operation  | Words, phrases, or symbols (meaning/*semantic* level)                           | Individual characters or bits (*syntactic* level)           |
| Mechanism           | Codebook - a lookup table mapping plaintext words/phrases to codewords          | Algorithm + key applied to transform characters/bits/blocks |
| What is transformed | Meaning of a message                                                            | Form/representation of a message                            |
| Example             | "The eagle has landed" $\rightarrow$ "Operation successful"; Morse code mapping | Caesar shift (each letter shifted by N); AES block cipher   |
| Security basis      | Secrecy of the codebook                                                         | Mathematical complexity of the algorithm and key space      |
| Modern use          | Mostly historical (diplomatic/military codes); compression                      | Foundation of modern cryptography (stream & block ciphers)  |

- In modern cryptography, we almost exclusively use **ciphers** (e.g., AES, RSA), not codes. The term "code" today is often used loosely/incorrectly to mean "cipher."

## Types of  Encryption Algorithms
Cryptographic systems are characterized along three independent dimensions:
1. The *type of operations* used for transforming plaintext to ciphertext. -> two general principles substitution and/or transposition, 
2. The *number of keys* used. -> Single key or Multiple-keys 
3. The way in which the *plaintext is processed* → Block Cipher and/or Stream Cipher

### Substitution Ciphers
Use the encryption algorithm to replace each character or bit of the plaintext message with a different character depending on a key.

-  *Monoalphabetic Substitution Ciphers*: Relies on a fixed replacement structure. i.e., the substitution is fixed for each letter of the alphabet.
	- e.g. Caesar Cipher, Atbash Cipher, ROT13, Affine, Baconian, Polybius Square, Simple Substitution, Codes and Nomenclators Cipher 

- *Homophonic Substitution Cipher*: a single plaintext letters can be replaced by any of several different ciphertext letters. (one alphabet, many synonyms)
	- Generally much more difficult to break than standard monoalphabetic ciphers.
	- relies on letter frequency to map more frequent characters to multiple letters, while less frequent characters can be married to just 1
	- homophonic encryption of the same letter is random (since one of the synonym is selected by random, you can't reverse it without recording which substitute was used, so it needs a decoding table of all synonyms).

- *Polyalphabetic Substitution Ciphers*: Make use of multiple alphabets in the same message to hinder decryption efforts. (It is like cycling through several monoalphabetic ciphers position-by-position at each letter of the plaintext)
	- e.g. Vigenère Cipher, Beaufort Cipher, Porta Cipher, Running Key Cipher, Autokey and `Gronsfeld` Cipher, Enigma Cipher

- *Polygraphic Substitution Ciphers*: This divide the plaintext into groups of letters. ⇒ Blocks 
	- is invented as an improvement of simple substitution ciphers.
	- e.g. Four-Square Cipher, Hill Cipher, Playfair Cipher

**Memory Aids**
**Core idea:** *Mono* = one, *Poly* = many, *Graphic* = letters/blocks.

| Type           | One-line memory                                   | Keyword trigger     | Examples (mnemonic)                                                                                                                                                                                                                                                                |
| -------------- | ------------------------------------------------- | ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Monoalphabetic | ONE fixed substitution map for the whole alphabet | "one map"           | **Caesar** = shift by 3 (C is the 3rd letter); **Atbash** = reverse alphabet (A↔Z); **ROT13** = rotate 13; **Affine** = A·x+B; **Baconian** = binary (A/B); **Polybius** = grid (POLYbius → square grid); **Simple Substitution** = random map; **Nomenclators** = code + codebook |
| Polyalphabetic | MANY alphabets in one message (rotating)          | "many alphabets"    | **Vigenère** = keyword tableau; **Beaufort** = self-inverse Vigenère; **Porta** = 13 alphabets; **Running Key** = book text as key; **Autokey** = key from plaintext; **Gronsfeld** = digit key; **Enigma** = machine (rotors)                                                     |
| Polygraphic    | MANY letters at a time as BLOCKS                  | "blocks of letters" | **Playfair** = pairs (digraphs) in 5×5 grid; **Hill** = matrix math on blocks; **Four-Square** = 4 grids                                                                                                                                                                           |
#### Monoalphabetic Ciphers
##### Caesar Cipher
aka Rotational Cipher, a type of monoalphabetic cipher
- involves replacing each letter of the alphabet with the letter standing three places further down the alphabet.
- Example: P = "Meet me in the class", use E = ROT3
	- C = "`phhwphlqwkhfodvv`"

- Encryption function $E(x)$ is mathematically expressed as: $E(x) = (x + k) \mod 26$
- Decryption function $D(x)$ is mathematically expressed as: $D(x)=(x-k) \mod 26$ 
	- $x$ - is the character we are encrypting and k is the shifting key.

#### Polyalphabetic Ciphers
##### [Vigenère Cipher]( https://crypto.interactive-maths.com/vigenegravere-cipher.html) 
- Uses a single encryption/decryption chart. 
- Encryption function $E(x)$ is mathematically expressed as: $E(x) = (x_i + k_i) \mod 26$
- Decryption function $D(x)$ is mathematically expressed as: $D(x)=(c_i-k_i) \mod 26$ 

Encryption steps:
1. Put the plaintext followed by the key. 
2. Repeat the key as many times as needed to establish a line of text that is the same length as the plaintext.
3. Convert each letter position from plaintext to ciphertext. 
	- By locating the column headed by the first plaintext character. 
	- Next, locate the row headed by the first key word character. 
	- Finally, locate where these two items intersect and write down the letter that appears there . 
	- Repeat steps above until done!

*Example (Encryption):*
- Plaintext: `ATTACKATDAWN`
- Key: `LEMON` → repeated: `LEMONLEMONLE`
- Vigenère table lookup (plaintext letter as column, key letter as row):
  - A + L = L
  - T + E = X
  - T + M = F
  - A + O = O
  - C + N = P
  - K + L = V
  - A + E = E
  - T + M = F
  - D + O = R
  - A + N = N
  - W + L = H
  - N + E = R
- **Ciphertext: `LXFOPVEFRNHR`**

*Example (Decryption):*
- Ciphertext: `LXFOPVEFRNHR`
- Key: `LEMON` → repeated: `LEMONLEMONLE`
- Vigenère table lookup (key letter as row, find ciphertext letter in that row → column header is plaintext):
  - L (row L) → L is in column A → A (L-L=A)
  - X (row E) → X is in column T → T (X-E=T) ...
  - F (row M) → F is in column T → T
  - O (row O) → O is in column A → A
  - P (row N) → P is in column C → C
  - V (row L) → V is in column K → K
  - E (row E) → E is in column A → A
  - F (row M) → F is in column T → T
  - R (row O) → R is in column D → D
  - N (row N) → N is in column A → A
  - H (row L) → H is in column W → W
  - R (row E) → R is in column N → N

#### Polygraphic Ciphers
##### [Playfair Cipher](https://crypto.interactive-maths.com/playfair-cipher.html) 
* **Type:** Symmetric Poly-graphic (Digraph) Substitution Cipher
* **History:** Invented in 1854 by Charles Wheatstone, but popularized by Lord Playfair. Used historically by British military forces up through WWII.

**Key Structure & Setup** 
1. $5 \times 5$ **Polybius Grid:** Combines $I$ and $J$ into a single cell to fit the 26-letter English alphabet into 25 cells.
2. **Key Insertion:** Choose a keyphrase (e.g., `"playfair example"`), strip spaces, remove duplicate letters, and write them sequentially into the grid. Fill remaining empty cells with the unused letters of the alphabet in alphabetical order.

**Encryption Algorithm** 
1. **Digraph Preparation:** 
	 * Split plaintext into pairs of two letters (digraphs).
	 * **Rule 1 (Repeated Letters):** If both letters in a pair are identical (e.g., `ee`), insert a padding character (typically `x`) between them $\to$ `ex`, `ex`.
	 * **Rule 2 (Odd Length):** If the message length is odd, append a trailing null letter (typically `x` or `q`) to complete the final digraph.

2. **Grid Substitution Rules:** For each pair $(L_1, L_2)$:
	 * **Same Row:** Replace each letter with the letter immediately to its **right** (wrap around to the far left if at the end of the row).
	 * **Same Column:** Replace each letter with the letter immediately **below** it (wrap around to the top if at the bottom of the column).
	 * **Rectangle (Different Row & Column):** Form a rectangle using the two letters as opposite corners. Replace each letter with the character in its **same row** at the horizontal corner opposite to it.

**Decryption Algorithm** 
* Reverse the shift:
	* **Same Row:** Shift **left** (wrap to far right).
	* **Same Column:** Shift **up** (wrap to bottom).
	* **Rectangle:** Swap corners using the identical horizontal intersection logic.

* Strip out placeholder padding letters (`x`) where contextually appropriate.

**Walkthrough Example** 
* **Key phrase:** `example` 
  * Unique key sequence: `e, x, a, m, p, l` $\to$ grid filled with remaining alphabet ($I/J$ shared):

$$
\begin{matrix} \text{E} & \text{X} & \text{A} & \text{M} & \text{P} \\ \text{L} & \text{B} & \text{C} & \text{D} & \text{F} \\ \text{G} & \text{H} & \text{I/J} & \text{K} & \text{N} \\ \text{O} & \text{Q} & \text{R} & \text{S} & \text{T} \\ \text{U} & \text{V} & \text{W} & \text{Y} & \text{Z} \end{matrix}
$$

* **Plaintext:** `"we will meet at the exit"`

- Plaintext Digraph Separation
	1. **w, e** $\to$ $\text{WE}$
	2. **w, i** $\to$ $\text{WI}$
	3. Next letters are **l, l** (duplicate). Insert $\text{X}$ $\to$ $\text{LX}$
	4. Remaining **l** pairs with **m** from "meet" $\to$ $\text{LM}$
	5. Next letters are **e, e** (duplicate). Insert $\text{X}$ $\to$ $\text{EX}$
	6. Remaining **e** pairs with **t** $\to$ $\text{ET}$
	7. Next letters are **a, t** $\to$ $\text{AT}$
	8. Next letters are **t, h** $\to$ $\text{TH}$
	9. Next letters are the **e** from "the" and the **e** from "exit" (**e, e**, duplicate). Insert $\text{X}$ $\to$ $\text{EX}$
	10. The remaining text from "exit" begins with the second **e**, pairing with **x** $\to$ $\text{EX}$
	11. The final letters are **i, t** $\to$ $\text{IT}$
	
	- The full sequence requires **11 pairs (22 letters)**:
$$\text{WE, WI, LX, LM, EX, ET, AT, TH, EX, EX, IT}$$
* Digraph Encryption for "th":
	* `t` is at Row 4, Col 5; `h` is at Row 3, Col 2.		
	* They define a rectangle. `t` becomes the letter on Row 4, Col 2 (`q`), and `h` becomes the letter on Row 3, Col 5 (`n`).
	* Digraph `th` $\to$ `QN`.

##### [Four-Square Cipher](https://crypto.interactive-maths.com/four-square-cipher.html) 
* **Type:** Symmetric Poly-graphic (Digraph) Substitution Cipher
* **Designer:** Invented by French cryptographer Félix `Delastelle` (1902).

**Key Structure & Setup** 
Arranges four $5 \times 5$ grids into a $2 \times 2$ block of squares, combining **I and J** into a single cell across all four matrices:
```
 Plaintext 1 (Top-Left)           Ciphertext 1 (Top-Right: "EXAMPLE")
 a   b   c   d   e      |      E   X   A   M   P
 f   g   h  i/j  k      |      L   B   C   D   F
 l   m   n   o   p      |      G   H  i/j  K   N
 q   r   s   t   u      |      O   Q   R   S   T
 v   w   x   y   z      |      U   V   W   Y   Z
------------------------+------------------------
 K   E   Y   W   O      |      a   b   c   d   e
 R   D   A   B   C      |      f   g   h  i/j  k
 F   G   H  i/j  L      |      l   m   n   o   p
 M   N   P   Q   S      |      q   r   s   t   u
 T   U   V   X   Z      |      v   w   x   y   z
 Ciphertext 2 (Bottom-Left: "KEYWORD")   Plaintext 2 (Bottom-Right)
```

1. **Top-Left & Bottom-Right Squares (Plaintext 1 & 2):** Contain the standard 25-letter alphabet in alphabetical order, with `I` and `J` sharing one cell.
2. **Top-Right Square (Ciphertext 1 - Key: `EXAMPLE`):** 
	 * Unique key letters: `E, X, A, M, P, L`.
	 * Unused alphabet letters appended in order: `B, C, D, F, G, H, I/J, K, N, O, Q, R, S, T, U, V, W, Y, Z`.
3. **Bottom-Left Square (Ciphertext 2 - Key: `KEYWORD`):** 
	 * Unique key letters: `K, E, Y, W, O, R, D`.
	 * Unused alphabet letters appended in order: `A, B, C, F, G, H, I/J, L, M, N, P, Q, S, T, U, V, X, Z`.

Unlike Playfair, this architecture removes edge cases (no "same row" or "same column" collapse rules). Any `J` in the plaintext is treated as `I`.

**Encryption Algorithm** 
1. Split plaintext into pairs: $(P_1, P_2)$ (treating any `j` as `i`).
2. If total character count is odd, pad the message with an `x`.
3. Locate $P_1$ in the **top-left plaintext square** $(\text{row } r_1, \text{col } c_1)$.
4. Locate $P_2$ in the **bottom-right plaintext square** $(\text{row } r_2, \text{col } c_2)$.
5. Determine intersection points:
	 * First ciphertext letter $C_1$: Locate intersection in **top-right ciphertext square** at $(\text{row } r_1, \text{col } c_2)$.
	 * Second ciphertext letter $C_2$: Locate intersection in **bottom-left ciphertext square** at $(\text{row } r_2, \text{col } c_1)$.
6. The ciphertext digraph is $(C_1, C_2)$.

**Decryption Algorithm** 
1. Locate $C_1$ in the **top-right ciphertext square** $(\text{row } r_1, \text{col } c_2)$.
2. Locate $C_2$ in the **bottom-left ciphertext square** $(\text{row } r_2, \text{col } c_1)$.
3. Cross-reference back to the plaintext squares:
	 * $P_1$ is at $(\text{row } r_1, \text{col } c_1)$ in the **top-left square**.
	 * $P_2$ is at $(\text{row } r_2, \text{col } c_2)$ in the **bottom-right square**.
4. Contextually resolve any `I/J` ambiguities during interpretation.

**Walkthrough Example** 
* **Keywords:** `example` (Top-Right), `keyword` (Bottom-Left)
* **Plaintext:** `"test plaintext"`
  * Replace `j` with `i` and split into digraphs: `te`, `st`, `pl`, `ai`, `nt`, `ex`, `tx` (padded).
  * Pair `te`:
	* `t` in Top-Left square $\to$ row 4, col 4.
	* `e` in Bottom-Right square $\to$ row 1, col 5.
	* Form intersections:
		* Top-Right square (row 4, col 5) $\to$ `T`
		* Bottom-Left square (row 1, col 4) $\to$ `W`
	* Ciphertext: `TW`.

  * Pair `st`:
	* `s` in Top-Left square $\to$ row 4, col 3.
	* `t` in Bottom-Right square $\to$ row 4, col 4.
	* Form intersections:
		* Top-Right square (row 4, col 4) $\to$ `S`
		* Bottom-Left square (row 4, col 3) $\to$ `P`
	* Ciphertext: `SP`.

	* Total ciphertext result: `TW SP GN MR NT EX TW`.

##### [Hill Cipher](https://crypto.interactive-maths.com/hill-cipher.html) 
* **Type:** Poly-graphic Substitution Cipher based on Modular Linear Algebra
* **Inventor:** Lester S. Hill (1929). First practical cipher operating simultaneously over more than two symbols algebraically.

**Mathematical Framework** 
* Letters mapped to numbers modulo 26:
$$
\text{A} = 0, \text{B} = 1, \dots, \text{Z} = 25
$$
* Key: An $n \times n$ invertible matrix $\mathbf{K}$ over $\mathbb{Z}_{26}$.
* Plaintext is divided into vectors of length $n$: $\mathbf{P} = \begin{pmatrix} p_1 \\ p_2 \\ \vdots \\ p_n \end{pmatrix}$.

**Encryption Formula** 
$$
\mathbf{C} \equiv \mathbf{K} \cdot \mathbf{P} \pmod{26}
$$
- Where $K$ is an $n \times n$ key matrix, $P$ is an $n \times 1$ plaintext column vector, $C$ is the ciphertext.
**Decryption Formula** 
$$
\mathbf{P} \equiv \mathbf{K}^{-1} \cdot \mathbf{C} \pmod{26}
$$
Where the modular inverse matrix $\mathbf{K}^{-1}$ is given by:
$$
\mathbf{K}^{-1} \equiv (\det(\mathbf{K}))^{-1} \cdot \operatorname{adj}(\mathbf{K}) \pmod{26}
$$

> [!note] **Key Invertibility Requirement:**
> A key matrix $\mathbf{K}$ is invertible modulo 26 **if and only if**:
> 1. $\det(\mathbf{K}) \neq 0 \pmod{26}$
> 2. $\gcd(\det(\mathbf{K}), 26) = 1$ (the determinant must be coprime to 26; i.e., not divisible by 2 or 13).

**Walkthrough Example (2 x 2)** 
* **Key word:** `"hill"` 
  * Converted to letters: $\text{h}=7, \text{i}=8, \text{l}=11, \text{l}=11$
$$
\mathbf{K} = \begin{pmatrix} 7 & 8 \\ 11 & 11 \end{pmatrix}
$$
* **Check Determinant:** 
$$
\det(\mathbf{K}) = (7 \cdot 11) - (8 \cdot 11) = 77 - 88 = -11
$$
$$
-11 \equiv 15 \pmod{26}$$
- Since $\gcd(15, 26) = 1$, the matrix is invertible.

**Encryption** 
* **Plaintext:** `"short example"`
* **Formatted:** `SHORTEXAMPLE` (12 letters, exactly 6 pairs—no padding required)

| Digraph | Letter Values | Matrix Multiplication ($K \cdot P$) | Modulo 26 | Ciphertext Digraph |
| --- | --- | --- | --- | --- |
| **SH** | $\begin{pmatrix} 18 \\ 7 \end{pmatrix}$ | $\begin{pmatrix} 7(18) + 8(7) \\ 11(18) + 11(7) \end{pmatrix} = \begin{pmatrix} 182 \\ 275 \end{pmatrix}$ | $\begin{pmatrix} 0 \\ 15 \end{pmatrix}$ | **AP** |
| **OR** | $\begin{pmatrix} 14 \\ 17 \end{pmatrix}$ | $\begin{pmatrix} 7(14) + 8(17) \\ 11(14) + 11(17) \end{pmatrix} = \begin{pmatrix} 234 \\ 341 \end{pmatrix}$ | $\begin{pmatrix} 0 \\ 3 \end{pmatrix}$ | **AD** |
| **TE** | $\begin{pmatrix} 19 \\ 4 \end{pmatrix}$ | $\begin{pmatrix} 7(19) + 8(4) \\ 11(19) + 11(4) \end{pmatrix} = \begin{pmatrix} 165 \\ 253 \end{pmatrix}$ | $\begin{pmatrix} 9 \\ 19 \end{pmatrix}$ | **JT** |
| **XA** | $\begin{pmatrix} 23 \\ 0 \end{pmatrix}$ | $\begin{pmatrix} 7(23) + 8(0) \\ 11(23) + 11(0) \end{pmatrix} = \begin{pmatrix} 161 \\ 253 \end{pmatrix}$ | $\begin{pmatrix} 5 \\ 19 \end{pmatrix}$ | **FT** |
| **MP** | $\begin{pmatrix} 12 \\ 15 \end{pmatrix}$ | $\begin{pmatrix} 7(12) + 8(15) \\ 11(12) + 11(15) \end{pmatrix} = \begin{pmatrix} 204 \\ 297 \end{pmatrix}$ | $\begin{pmatrix} 22 \\ 11 \end{pmatrix}$ | **WL** |
| **LE** | $\begin{pmatrix} 11 \\ 4 \end{pmatrix}$ | $\begin{pmatrix} 7(11) + 8(4) \\ 11(11) + 11(4) \end{pmatrix} = \begin{pmatrix} 109 \\ 165 \end{pmatrix}$ | $\begin{pmatrix} 5 \\ 9 \end{pmatrix}$ | **FJ** |

**Ciphertext:** `APADJTFTWLFJ`



**Decryption steps** 
**1. Multiplicative inverse** of $15 \pmod{26}$: $\det(K)^{-1}$ 
We find an integer $d$ such that:
$$15 \cdot d \equiv 1 \pmod{26}$$
Testing multiples: 
$$15 \times 7 = 105 = (4 \times 26) + 1 \equiv 1 \pmod{26}$$
$$\det(K)^{-1} \equiv 7 \pmod{26}$$
**2. Computing the Adjugate Matrix**, $\operatorname{adj} (K)$ 
For a $2 \times 2$ matrix $\begin{pmatrix} a & b \\ c & d \end{pmatrix}$, the adjugate is $\begin{pmatrix} d & -b \\ -c & a \end{pmatrix}$:
$$\operatorname{adj}(K) = \begin{pmatrix} 11 & -8 \\ -11 & 7 \end{pmatrix} \equiv \begin{pmatrix} 11 & 18 \\ 15 & 7 \end{pmatrix} \pmod{26}$$

**3. Computing the Decryption Key $K^{-1}$** 
$$K^{-1} \equiv \det(K)^{-1} \cdot \operatorname{adj}(K) \pmod{26}$$
$$K^{-1} \equiv 7 \begin{pmatrix} 11 & 18 \\ 15 & 7 \end{pmatrix} = \begin{pmatrix} 77 & 126 \\ 105 & 49 \end{pmatrix} \pmod{26}$$

Reducing modulo 26:
$$K^{-1} = \begin{pmatrix} 25 & 22 \\ 1 & 23 \end{pmatrix}$$

*(Verification: $K \cdot K^{-1} = \begin{pmatrix} 7 & 8 \\ 11 & 11 \end{pmatrix} \begin{pmatrix} 25 & 22 \\ 1 & 23 \end{pmatrix} = \begin{pmatrix} 183 & 338 \\ 286 & 495 \end{pmatrix} \equiv \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} \pmod{26}$)*

* **Ciphertext:** `APADJTFTWLFJ` 
* **Decryption Matrix:** $K^{-1} = \begin{pmatrix} 25 & 22 \\ 1 & 23 \end{pmatrix}$ 

| Cipher Digraph | Numerical Vector | Matrix Multiplication ($K^{-1} \cdot C$) | Modulo 26 | Plaintext Digraph |
| --- | --- | --- | --- | --- |
| **AP** | $\begin{pmatrix} 0 \\ 15 \end{pmatrix}$ | $\begin{pmatrix} 25(0) + 22(15) \\ 1(0) + 23(15) \end{pmatrix} = \begin{pmatrix} 330 \\ 345 \end{pmatrix}$ | $\begin{pmatrix} 18 \\ 7 \end{pmatrix}$ | **SH** |
| **AD** | $\begin{pmatrix} 0 \\ 3 \end{pmatrix}$ | $\begin{pmatrix} 25(0) + 22(3) \\ 1(0) + 23(3) \end{pmatrix} = \begin{pmatrix} 66 \\ 69 \end{pmatrix}$ | $\begin{pmatrix} 14 \\ 17 \end{pmatrix}$ | **OR** |
| **JT** | $\begin{pmatrix} 9 \\ 19 \end{pmatrix}$ | $\begin{pmatrix} 25(9) + 22(19) \\ 1(9) + 23(19) \end{pmatrix} = \begin{pmatrix} 643 \\ 446 \end{pmatrix}$ | $\begin{pmatrix} 19 \\ 4 \end{pmatrix}$ | **TE** |
| **FT** | $\begin{pmatrix} 5 \\ 19 \end{pmatrix}$ | $\begin{pmatrix} 25(5) + 22(19) \\ 1(5) + 23(19) \end{pmatrix} = \begin{pmatrix} 543 \\ 442 \end{pmatrix}$ | $\begin{pmatrix} 23 \\ 0 \end{pmatrix}$ | **XA** |
| **WL** | $\begin{pmatrix} 22 \\ 11 \end{pmatrix}$ | $\begin{pmatrix} 25(22) + 22(11) \\ 1(22) + 23(11) \end{pmatrix} = \begin{pmatrix} 792 \\ 275 \end{pmatrix}$ | $\begin{pmatrix} 12 \\ 15 \end{pmatrix}$ | **MP** |
| **FJ** | $\begin{pmatrix} 5 \\ 9 \end{pmatrix}$ | $\begin{pmatrix} 25(5) + 22(9) \\ 1(5) + 23(9) \end{pmatrix} = \begin{pmatrix} 323 \\ 212 \end{pmatrix}$ | $\begin{pmatrix} 11 \\ 4 \end{pmatrix}$ | **LE** |

**Decrypted Plaintext:** `SHORTEXAMPLE`

### Transposition Cipher
- Uses an encryption algorithm to rearrange the letters of a plaintext message, forming the ciphertext message.
- The letters or words of the plaintext are reordered in some way, fixed by a given rule (the key).

Two kind of Transposition cipher
1. **Simple Transpositional** Cipher 
	- Used to simply reverse the letters of the message 
	- Call it Reverse Transposition cipher 
	- Ex. ”Transpositional” -> ”`lanoitisopsnart`” 

2. **Columnar Transpositional** Cipher 
	- Referred as *Scytale* transposition

##### Columnar Transpositional Cipher
First step is to take the letters of the keyword and number them in alphabetical order.
- The first appearance of the letter A receives the value 1; 
- The second appearance is numbered 2. and so on. 

Ex: P = ”Computer Security and Information System” with a key "section" 
From "SECTION" ->
- C takes value 1
- E takes value 2
- I takes value 3
- N takes value 4
- O takes value 5
- S takes value 6
- T takes value 7

Now build the grid (7 columns, key = section). Spaces become `_`. Plaintext padded to a multiple of 7 with `_`:

Plaintext: `Computer_Security_and_Information_System`

| section | 6   | 2   | 1   | 7   | 3   | 5   | 4   |
| ------- | --- | --- | --- | --- | --- | --- | --- |
| (key)   | S   | E   | C   | T   | I   | O   | N   |
|         | C   | o   | m   | p   | u   | t   | e   |
|         | r   | _   | S   | e   | c   | u   | r   |
|         | i   | t   | y   | _   | a   | n   | d   |
|         | _   | I   | n   | f   | o   | r   | m   |
|         | a   | t   | i   | o   | n   | _   | S   |
|         | y   | s   | t   | e   | m   | _   | _   |

Read columns in numbered order (1 → 7): column 3, 2, 5, 7, 6, 1, 4:
- Col 3 (value 1): `mSynit` 
- Col 2 (value 2): `o_tIts` 
- Col 5 (value 3): `ucaonm` 
- Col 7 (value 4): `erdmS_` 
- Col 6 (value 5): `tunr__` 
- Col 1 (value 6): `Cri_ay` 
- Col 4 (value 7): `pe_foe` 

**Ciphertext**: `mSynito_tItsucaonmerdmS_tunr__Cri_aype_foe` 


E.g. 
Assume a cipeher text dipped into Columnar transposition with key ”exploit”. what would be the message? C= `bcngmethhiciy*e*roo**twy*ms**lttramienoss*ea**p*e`

**Decoding steps (key = ”exploit”):** 
1. Number the key letters alphabetically (first appearance gets 1):
   - E → 1, X → 7, P → 5, L → 3, O → 4, I → 2, T → 6
   - So columns read in order: E(1), I(2), L(3), O(4), P(5), T(6), X(7)
   - Column positions in the grid: pos1=E, pos6=I, pos4=L, pos5=O, pos3=P, pos7=T, pos2=X

2. Ciphertext length = 49, key length = 7 → 7 rows of 7. Split ciphertext into 7 chunks of 7 (in numbered-column order):
   - Col E (pos1): `bcngmet` 
   - Col I (pos6): `hhiciy*` 
   - Col L (pos4): `e*roo**` 
   - Col O (pos5): `twy*ms*` 
   - Col P (pos3): `*lttram` 
   - Col T (pos7): `ienoss*` 
   - Col X (pos2): `ea**p*e` 

1. Fill the grid column by column in numbered order (1→7), then read row by row:

| E | X | P | L | O | I | T |
| - | - | - | - | - | - | - |
| b | e | * | e | t | h | i |
| c | a | l | * | w | h | e |
| n | * | t | r | y | i | n |
| g | * | t | o | * | c | o |
| m | p | r | o | m | i | s |
| e | * | a | * | s | y | s |
| t | e | m | * | * | * | * |

2. Read left-to-right, top-to-bottom, replacing `*` with a space:
**Decoded message: `be ethical when trying to compromise a system`**

##### Modern Cryptography
> A *cipher* is another word for a coded message.

During World War II, most German codes were predominantly based on the Enigma machine.
- A British cryptanalysis group first broke the Enigma code early in World War II, one of the first uses of computers!
- By 1948, cryptographers started to use advanced mathematical techniques to:
	- Calculate ciphers, and
	- Prevent computers from unscrambling the ciphers.

**Computers** 
- Modern encryption algorithms rely on encryption keys to ensure the confidentiality of encrypted data.
- There are two different methods of encryption keys:
	1. **Symmetric key**: uses the same key to encrypt and decrypt a message.
	2. **Asymmetric key**: uses two different keys.


| Aspect          | Symmetric Key                                                                                                                           | Asymmetric Key                                                                                                              |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| **Benefits**    | Fast and efficient; low computational cost; well-suited for encrypting large amounts of data.                                           | No need to securely share a secret key; provides authentication and non-repudiation via key pairs; better key distribution. |
| **Limitations** | Key distribution problem: the same secret key must be shared securely; does not scale well; no built-in authentication/non-repudiation. | Slower and computationally expensive; not ideal for bulk data encryption; longer keys needed for equivalent security.       |

In practice, the two are combined: asymmetric cryptography is used to securely exchange a symmetric key, and the symmetric key is then used for fast bulk encryption (hybrid encryption).

# CH 4: Symmetric Encryption
The same cryptographic key is used to encrypt and decrypt the message.
So, the security of a symmetric algorithm rests in the secrecy of the key.

There are two different techniques in Symmetric cryptography:
1. Stream ciphers - Encrypt the bits of the message one at a time. 
2. Block ciphers - Take a number of bits and encrypt them as a single unit. 
	- Blocks of 64 bits are commonly used. 
	- The Advanced Encryption Standard (AES), uses block sizes with a multiple of 32 bits.

- Usually much faster to execute than asymmetric algorithms.

**Drawbacks of Symmetric Encryption** 
- Key distribution - The key must be exchanged between parties via a secure channel before any encryption can occur.
- Does not implement non-repudiation -> because any communicating party can encrypt or decrypt with the shared key, there is no way to tell where the message originated.
- Not scalable - difficult for large groups to communicate. 
	- Secure private communication between individuals in the group is possible with secret/shared key.
	- Generating, securely distributing, storing, and rotating $𝑂(𝑛^2)$ keys becomes unmanageable for large groups.

### Data Encryption Standard (DES)
Developed by IBM in 1975, widely adopted in 1997 by National Bureau of Standards (now NIST).
DES is based on: 
- Symmetric key encryption with block ciphers.
- Uses the **Feistel Cipher Structure** 
- Has multiple rounds of encryption.
- Uses Substitution-Permutation Network (SPN)

##### Feistel Cipher
Is a framework for building cryptographic algorithms, used by all symmetric block ciphers.
How does it work?
- First It takes plaintext $P$ and a secret key $K$.
- Then, the plaintext block is divided into two halves, $L_0$ and $R_0$.
- Each two halves of the data pass through $n$ rounds of processing and then combine to produce the ciphertext block.
- A substitution is performed on the left half of the data, by applying a **Rounding Function**.

##### DES
Uses a fixed key length of 56.
- May be susceptible to brute-force attacks (BFA) that have sufficient resources.
- Encrypts data in blocks of 64-bits.
- The encryption process consists of multiple rounds of processing of the plaintext.
- Each round consisting of **Substitution** step followed by a **Permutation** step.
	- **Permutation** is the process of interchanging of the two halves of the data.
	- The encryption process is made of two permutations (done with "P-boxes"), which we will call *initial* and *final* permutations.
- Decryption uses the ciphertext as input to the DES algorithm, then uses the sub keys $K_i$ in reverse order. ($K_{16}$ - $K_1$)

**Encryption** 
Step 1: Generating the subkeys:
- The original 64-bit key ($K_{\text{original}}$) is permuted using **PC-1** (Permuted Choice 1), which drops the 8 parity bits and produces a 56-bit key ($K_{\text{updated}}$).
- Split $K_{\text{updated}}$ into two 28-bit halves: left ($K_{L,0}$) and right ($K_{R,0}$).
- For each round $i = 1, 2, \dots, 16$:
	- Apply a **Left Circular Shift** ($LCS_i$) independently to both halves to get $K_{L,i}$ and $K_{R,i}$:
		- Shift by $1$ bit for rounds $i \in \{1, 2, 9, 16\}$.
		- Shift by $2$ bits for all other rounds.
	- Concatenate the two halves ($K_{L,i} \parallel K_{R,i}$) and apply **PC-2** (Permuted Choice 2) to compress and permute the 56 bits into a 48-bit subkey $K_i$.
	- Carry $K_{L,i}$ and $K_{R,i}$ forward as the input to the next round.
- After 16 rounds, this yields 16 subkeys ($K_1$ through $K_{16}$), each 48 bits long.

Step 2: Initial Permutation (IP):
- Take the 64-bit plaintext block $P$ and pass it through the **Initial Permutation ($IP$)** table.
- Split the permuted 64-bit block into two 32-bit halves: left ($L_0$) and right ($R_0$).

Step 3: 16 Feistel Rounds:
- For each round $i = 1, 2, \dots, 16$, update the two halves as:
	- $L_i = R_{i-1}$ 
	- $R_i = L_{i-1} \oplus f(R_{i-1}, K_i)$ 
- Inside the round function $f(R_{i-1}, K_i)$:
	- **Expansion ($E$)**: Expand the 32-bit right half $R_{i-1}$ to 48 bits using the Expansion P-box ($E$).
	- **Key Mixing ($\oplus$)**: XOR the 48-bit expanded result with the 48-bit subkey $K_i$ to get $E(R_{i-1}) \oplus K_i$.
	- **Substitution (S-boxes)**: Split the 48-bit result into eight 6-bit blocks and pass each through its corresponding **S-box** ($S_1$ through $S_8$), mapping each 6-bit input to a 4-bit output (32 bits total).
	- **Permutation ($P$)**: Permute the 32-bit S-box output using the straight **P-box** ($P$) to obtain $f(R_{i-1}, K_i)$.

Step 4: Final Swap and Final Permutation ($IP^{-1}$):
- After round 16, swap the two halves to form the 64-bit block $R_{16} \parallel L_{16}$.
- Apply the **Final Permutation ($IP^{-1}$)**, which is the inverse of $IP$, to produce the final 64-bit ciphertext $C$.

### Triple - Data Encryption (3DES)
Born to solve the too-short key problem with DES, it does this by applying DES three times in a  row to a plaintext.
A method of encrypting data with 3DES is EDE (encrypt-decrypt-encrypt).
$$C = E(K_3, D(K_2, E(K_1, P)))$$

**Encryption** 
Step 1: The message is encrypted with the first 56-bit key, $K_1$.
Step 2 : The data is decrypted with a second 56-bit key, $K_2$. 
Step 3 : The data is again encrypted with the third 56-bit key, $K_3$.

The EDE procedure provides encryption with an effective key length of 168 bits.
Decryption goes in the Opposite direction Decrypt-Encrypt-Decrypt(DED).

### Advanced Encryption Standard (AES)
AES was initiated through the call for candidate encryption schemes to replace DES by NIST.
It has a variable key length (and in the original Rijndael specification, variable block length as well):
- Rijndael specifies how to encrypt blocks of length 128, 192, or 256 bits using keys of 128, 192, or 256 bits (a total of 9 combinations of key and block lengths).
- The standardized **AES** fixes the block size at **128 bits** and supports three key lengths, which determine the number of rounds:
	- **AES-128** (128-bit key): $10$ rounds ($11$ round keys)
	- **AES-192** (192-bit key): $12$ rounds ($13$ round keys)
	- **AES-256** (256-bit key): $14$ rounds ($15$ round keys)

AES was chosen to replace DES (too weak) and 3DES (too slow). AES is roughly 5x faster than DES.
- AES is based on a **Substitution-Permutation Network (SPN)**, comprising a series of linked operations.
- It has two main components: **Key Generation (Key Expansion)** and **The AES Function (Rounds)**.
- The 128-bit input data is arranged into a $4 \times 4$ byte matrix (called the **state**).

##### 1. Key Generation (from the Original Key)
1. **RotWord (Last Column)**: Take the 4th (last) column of the current key state ($4C_{k,C}$) and perform a cyclic upward byte rotation.
$$\text{RotWord}\left(\begin{bmatrix} b_0 \\ b_1 \\ b_2 \\ b_3 \end{bmatrix}\right) = \begin{bmatrix} b_1 \\ b_2 \\ b_3 \\ b_0 \end{bmatrix}$$

2. **Whitening / 1st Column ($1C_{k,1}$)**: XOR the 1st column of the current key state ($1C_{k,C}$), the Sub-Byte result, and the Round Constant ($RCON$):
$$1C_{k,1} = 1C_{k,C} \oplus \text{SubByte}(\text{RotWord}(4C_{k,C})) \oplus RCON$$
2. **Remaining Columns**: Compute each subsequent column of the new round key by XORing the previous new column with the corresponding column of the current key state:
	- **2nd Column**: $2C_{k,1} = 1C_{k,1} \oplus 2C_{k,C}$ (where $2C_{k,C}$ is the 2nd column of the current key state)
	- **3rd Column**: $3C_{k,1} = 2C_{k,1} \oplus 3C_{k,C}$ (where $3C_{k,C}$ is the 3rd column of the current key state)
	- **4th Column**: $4C_{k,1} = 3C_{k,1} \oplus 4C_{k,C}$ (where $4C_{k,C}$ is the 4th column of the current key state)
3. Repeat this process for each round to generate all required round keys ($\text{Key}_0$ through $\text{Key}_N$, where $N \in \{10, 12, 14\}$).

##### 2. The AES Function (Rounds)
Rounds come in three flavors in AES:
- **Initial Round**: AddRoundKey (XOR state with round $\text{Key}_0$).
- **Main Rounds** (repeated $N - 1$ times): $\text{SubBytes} \Rightarrow \text{ShiftRows} \Rightarrow \text{MixColumns} \Rightarrow \text{AddRoundKey}$.
- **Final Round** (round $N$): $\text{SubBytes} \Rightarrow \text{ShiftRows} \Rightarrow \text{AddRoundKey}$ (MixColumns is omitted).

**Round Operations:**
- **SubBytes (Substitution)**: A non-linear byte-by-byte substitution where each byte in the $4 \times 4$ state matrix is replaced using the predefined AES **S-box** (provides confusion).
- **ShiftRows (Permutation)**: Cyclically shifts each row of the $4 \times 4$ state matrix to the left by an offset equal to its row index:
	- Row $0$: shifted by $0$ bytes (unchanged)
	- Row $1$: shifted left by $1$ byte
	- Row $2$: shifted left by $2$ bytes
	- Row $3$: shifted left by $3$ bytes
- **MixColumns (Diffusion)**: Multiplies each column of the state matrix by a fixed invertible matrix over the finite field $GF(2^8)$, mixing the 4 bytes within each column (omitted in the final round).
- **AddRoundKey**: Bitwise XORs the $4 \times 4$ state matrix with the $4 \times 4$ round key for the current round ($\text{State} \oplus \text{Key}_i$).

##### 3. Decryption
Decryption reverses the encryption process using the round keys in reverse order ($\text{Key}_N$ down to $\text{Key}_0$) and applying the inverse operations: **InvShiftRows**, **InvSubBytes**, **AddRoundKey**, and **InvMixColumns** (omitting **InvMixColumns** in the final decryption round).

AES Encryption process:
![[Pasted image 20261223172342.png|562]]

# CH 5: Asymmetric Encryption
AKA public key algorithms.
- It provides a solution to the weakness of symmetric encryption algorithms.

Uses a **pair** of keys which are related mathematically.
- A message encrypted with one can ONLY be decrypted by the other. 
- `public key` - is shared with all users.
- `private key` - is only known by the user.

- The decryption key cannot be calculated from the encryption key and vice versa.
- The usual key length for asymmetric algorithms ranges from 512 to 2048 bits.
- Asymmetric algorithms are relatively slower, up to 1000x times slower than symmetric algorithms.

- Asymmetric algorithms design is based on computational problems such as:
1. Factoring extremely large numbers
2. Computing discrete logarithms of extremely large numbers

### Diffie-Hellman
Whitefield Diffie and Martin Hellman developed this algorithm in the 1976, for the purpose of exchanging a secret key securely.
Its security stems from the difficulty of calculating the discrete logarithms of huge numbers.
- The protocol allows two users to exchange a secret key over an insecure medium without any prior secrets.

The protocol has two system parameters, p and g.
- Both are public and may be used by everybody.
- `p` is a prime number
- `g` (called a generator) is an integer that is smaller than `p` with the following property:
	- For every number between `1` and `1-p` inclusive, there is a power `k` of `g` such that, $n=g^k \mod p$.

**STEPS** 
1. Both users agree on Global Public Elements, i.e. *p is a prime number* and *g primitive root of p*.
2. `UserA` chooses a random number `A` and sends `UserB` public valued $A' = g^A \mod p$.
3. `UserB` chooses a random number `B` and sends `UserA` public value $B' = g^B \mod p$.
4. `UserA` computes $k=(B')^A \mod p$. 
5. `UserB` computes $k'=(A')^B \mod p$.
6. Both `k` and `k'` are equal to $g^{(AB)} \mod p$.

- `UserA` and `UserB` now have a shared key `(k = k')` 
	- An untrusted third-party listening in on the untrusted channel wouldn't be able to figure out the shared secret key because, computing a discrete logarithm of `A'` or `B'` is practically unfeasible).

**Example**
Assume `UserA` and `UserB` want to share their key over an insecure TCP/IP medium. They agree on $p = 353$ and $g = 3$.
1. $p = 353$ and $g = 3$.
2. `UserA` generates a random number $A = 210$, computes $Pub_A = 3^{210} \mod 353 = 152$, and sends it to `UserB`.
3. `UserB` generates a random number $B = 86$, computes $Pub_B = 3^{86} \mod 353 = 113$, and sends it to `UserA`.
4. `UserA` computes $K = (113)^{210} \mod 353 = 111$.
5. `UserB` computes $K' = (152)^{86} \mod 353 = 111$.

### Rivest, Shamir, Adelman (RSA)
Invented in 1977.
Compared to other algorithms it is the easiest to understand and implement.
- It is a **block cipher** in which the plaintext and ciphertext are integers between 0 and n-1 for some n.

Steps to generate Public and Private keys:
1. Select two large prime numbers `p` and `q`.
2. Compute $n = p \times q$.
3. Compute $\phi(n) = (p-1)\times (q-1)$.
4. Choose an integer $e$, with the constraints that $1 < e < \phi(n)$ and $\gcd(\phi(n), e) = 1$ ($\phi$ and $e$ are co-primes).
5. Calculate the private key exponent $d$ as the modular inverse of $e \bmod \phi(n)$, i.e., $e \cdot d \equiv 1 \pmod{\phi(n)}$, or equivalently $d = \frac{1 + K\phi(n)}{e}$ for some integer $K$ that makes $d$ a whole number.

- Both users must know the values of `n` and `e`, and only the receiver knows `d`.
- The public key in here is `Pub={e, n}` and the private key is `Pvt={d,n}`.

- Encryption and decryption has the `ff` form, for some plaintext `P` and ciphertext block `C`:
	- $C = P^e \mod n$  - for encryption
	- $P = C^d \mod n$  - for decryption

**Example**
Suppose in an RSA cryptosystem, `UserA` uses two prime numbers $p = 13$ and $q = 17$ to generate the public and private keys. If the public key exponent of `UserA` is $e = 35$, what would be the private key set?
1. $p = 13$ and $q = 17$.
2. $n = p \times q = 13 \times 17 = 221$, so the public key is $\{35, 221\}$.
3. $\phi(n) = (p - 1)(q - 1) = 12 \times 16 = 192$.
4. $35 \cdot d \equiv 1 \pmod{192} \implies d = \frac{1 + 2(192)}{35} = 11$, so the private key is $\{11, 221\}$.

### Hashing Algorithm
A mechanisms used for data integrity assurance.
Based on a one -way mathematical function, that is relatively easy to compute but harder to reverse.
**Hash function** 
- A one way function that accepts *input data* and produces a **fixed-length** digest (fingerprint) of the **input data**. (Typo on the slides say "output data", which makes 0 sense, maybe "as the output data" makes sense since the fingerprint is the output)
- The digest is *cryptographically strong*:
	- It is impossible to recover input data from its digest. 
	- If the input data changes just a little, the digest (fingerprint) changes substantially in what is called an **avalanche effect**.

Hashing only prevents the message from being changed accidentally. 
- That is, by a communication error!
- They cannot ensure that data was not deliberately changed.

Well known Hash Functions:
- Message Digest 5 (MD5)
- Secure Hash Algorithm (SHA -> SHA1 - 160bit, SHA2 -> SHA256, 384, 512, SHA3)
- Hash-Based Message Authentication Code (HMAC) 
- Whirlpool

Three basic characteristics of Hash functions:
1. Secure - non-reversible function
2. Fixed size hash-value
3. Unique hash-value

##### Applications of Hashing Algorithms
- Data Integrity - to verify the integrating of data by comparing hash values before or after transmission or storage.
- Digital Signatures - hash functions are used to generate a hash, which is then signed with a private key.
- Password Hashing - to store passwords securely. (Even if a user finds the hash, hard to reverse)
- Blockchain  - linking blocks together and ensuring the integrity of the entire chain.
- Data deduplication - to identify and eliminate duplicate data(same hash) in storage.

#### Secure Hash Algorithm
Developed by NSIT in 1994, first version was SHA-1.
- It takes a message of less than $2^{64}$ and produces a 160-bit message digest(hash).
- Designed similarly to MD5 but is slower than MD5.

| Parameter               | SHA-1      | SHA-224    | SHA-256    | SHA-384     | SHA-512     | SHA-512/224 | SHA-512/256 |
| :---------------------- | :--------- | :--------- | :--------- | :---------- | :---------- | :---------- | :---------- |
| **Message Size**        | $< 2^{64}$ | $< 2^{64}$ | $< 2^{64}$ | $< 2^{128}$ | $< 2^{128}$ | $< 2^{128}$ | $< 2^{128}$ |
| **Word Size**           | 32         | 32         | 32         | 64          | 64          | 64          | 64          |
| **Block Size**          | 512        | 512        | 512        | 1024        | 1024        | 1024        | 1024        |
| **Message Digest Size** | 160        | 224        | 256        | 384         | 512         | 224         | 256         |
| **Number of Steps**     | 80         | 64         | 64         | 80          | 80          | 80          | 80          |
| **Security**            | 80         | 112        | 128        | 192         | 256         | 112         | 128         |

#### SSL and TLS
Netscape originally developed Secure Socket Layer (SSL) - and was accepted by the WWW as the standard for authenticated and encrypted communications between clients and servers.
- SSL is application/protocol independent.
- It negotiates encryption keys and authenticate the server before data is exchanged by the higher-level application.

The SSL Handshake Protocol consists of two phases: 
1. **Server authentication**: The client and server agree on the protocol version and cipher suite, and the server sends its digital certificate so the client can verify the server's identity and establish a shared session key.
2. **Optional client authentication**: If requested by the server, the client sends its own digital certificate and proves ownership of its private key so the server can verify the client's identity before exchanging encrypted data.

#### Digital Signature
Uses an advanced mathematical technique to check the authenticity and integrity of digital messages and documents.
Two goals:
1. Assure the message truly came from the claimed sender (non-repudiation)
2. Assure the recipient that the message was not altered in transit.

Commonly used for: 
- Financial transactions
- E-mail service providers
- Software distribution

#### Public Key infrastructure (PKI)
Can be used as a framework for security services such as encryption, authentication and non-repudiation.
- When public key are exchanged, their authentication must be guaranteed.
- Since a potential attacker could intercept the communication and replace the PK with his own.
	- A mechanism is needed to verify relation between PK and the person using that key.
	- It is important to securely obtain the public key.

There are two non-scalable solutions to this problem:
1. Exchanging the public keys out-of-band or over a secure channel
	- Telephone or regular mail, or over a secure and already protected channel.
2. Exchanging the public keys over an insecure channel
	- The received keys have to be verified out-of-band.
	- By reading the key back over the telephone to the sending party.

- Both approaches are rather cumbersome in practice and do not scale.

Another problem is that public-key exchanges must be made between any two communicating parties. 
- If $n$ number of parties need to communicate with each other, the number of PK exchanges increases as $n\times(n-1)$.

**Pretty Good Privacy (PGP)** - one solution to the above problem.
- Based on public-key cryptography and uses digital signing of public keys.
- PGP was designed to provide all 4: Privacy, Integrity, Authentication and non-repudiation.

***PGP Encryption***
1. The message is hashed using a hashing function to create a *digest*.
2. The digest is encrypted (signed) using the **sender's private key** to form a signed digest, which is then appended to the original message.
3. The original message and signed digest are encrypted using a one-time **secret (session) key** created by the sender.
4. The secret key is encrypted using the **receiver's public key**.
5. Both the encrypted secret key and the encrypted combination of message and signed digest are sent together.

***PGP Drawbacks*** 
- Administrative difficulty
- Compatibility issues: parties may use distinct PGP
- Complexity

*Solution*? -> use a trusted **third-party cryptographic protocol**. (Better scaling and management)
The PKI relies on the concept of a trusted third-party.
Trusted third party and the associated enrollment protocol combine to form a method that enables scalability.
The use of a trusted third-party protocol is based on the digital signing of PKs.
1. One central authority signs all the PKs, and everybody trusts it.
2. The authority’s PK is distributed among the users, who can use it to verify the signatures on public keys of other users.

How to make sure the trust is mutual? 
- All end users enroll with the CA; that is, they submit their names and public keys to the CA.

**Phase 1**: Displays a network in which each entity has a pair of asymmetric cryptographic keys, a public and a private key.
1. Both the Sender (**S**) and Receiver (**R**) get the CA's public key so they can verify certificates signed by the CA.
2. Both **S** and **R** send their own public keys to the CA to be certified.

**Phase 2**: the CA verifies the submit information, & if it is verified to be correct:
1. The CA signs the submitted public keys with its private key.
2. The signed documents (their names, and Pks together with the CA's signature) are sent back to the end users.

**Phase 3**: the users can establish point -to- point link by exchanging their signed Pks.
1. S & R can mutually exchange keys over an untrusted network
2. They use the CA's digital signature as the protection mechanism in the exchange.

**PKI Topologies of Trust** 
1. Single root CA
	- Simple but has single point of failure
	- Not suitable for large-scale deployments.
2. Hierarchical CA
	- CAs can issue certificates to both end users and subordinate CAs. 
	- Subordinate CAs can in turn, issue certificates to end users and other CAs.
	- More scalable and manageable.
	- But more difficult to find the certification path.


# CH 6: Authentication & Access Control
Access control is the process of granting or denying resources or services on a computer system or network.

**Access Control Steps** 
- **Identification** - A priori process of identifying the availability of entity. (e.g. Entering a username) -> considered "Public" info
- **Authentication** - The process of verifying the identity of the subject by comparing one or more factors against the database of valid identities. - Considered "Private" info
	- Identification and authentication are always together as a single two-step process.
- **Authorization:** System grants permission to take specific actions or log in.
* **Access:** Control is transferred, allowing the user to interact with specific permitted resources.

For authentication to take place, the user must be first registered. STEPS:
1. The applicant applies for RA(registration authority) to become subscriber of the CSP (credential service provider)
2. CSP engages in exchanging electronic credentials and tokens.
	- Token - encrypted password or keys or other
	- Credential - DS(data structure) that binds identity info and other attributes to a token possessed by a subscriber.
3. Registration confirmation is carried out.

After registration -> Authentication -> Authorization.
- The party to be authenticated is called a **Claimant**. 
- The party verifying that identity is called a **Verifier**.

Authentication Process Steps:
1. Claimant demonstrates possession and control of a token to the verifier.
2. Verifier verifies the claimant is the subscriber named in the corresponding credential,
	- The verifier passes on an assertion about the identity of the subscriber to the RP (relaying party), the assertion includes information about a subscriber.
3. The RP uses the authenticated information provided by the verifier to make access control and authorization decisions.

![[Pasted image 20261230091015.png|637]]
Fig: E-Authentication Architectural model

Authentication relies on three primary factors:
* **Something you know:** Passwords, PINs.
* **Something you have:** Smart cards, physical hardware tokens.
* **Something you are:** *Static Biometrics* such as fingerprint, iris/retina scan, or hand geometry.
* **Something you can do**: *Dynamic Biometrics* like voice pattern, handwriting and typing rhythm.

Biometric performance is measured using three key metrics:
* **False Acceptance Rate (FAR):** Percentage of unauthorized users incorrectly granted access.
* **False Rejection Rate (FRR):** Percentage of legitimate users incorrectly denied access.
* **Crossover Error Rate (CER):** The point where FAR and FRR are equal; a lower CER indicates a more accurate biometric system.

### Ways of Authentication
##### 1. Password based authentication
- Every system requires `UserID` + `password`.
- The Password serves to authenticate the ID of the individual logging in.
- `UserID` provides security by determining whether the user is authorized is authorized to gain access to a system, by determining the privileges of the user.
- The ID is used in what is referred to as "discretionary access control".

**Hashed password and Salt value** 
To load a new password into a system, the user selects a password.
- Then the password is combined with a fixed length salt value.
- Salt can be
	1. Related to the time at which the password is assigned to the user - older impl.
	2. Use a Pseudorandom number - modern implementations
- The `password + salt` serves as input to a hash algorithm to produce a fixed length hash code/password.
- The hash is then stored together with a plaintext copy of the salt in the password file for the `UserID`.
- For authentication we use the `UserID` to find the salt and hashed password and compare the `input password + salt` hash value to the stored hash value.
##### 2. Token-Based authentication
Token - an object that a user possesses for the purpose of user authentication. e.g. electronic keycards, memory cards, smart cards, physical keys.

The most commonly used:
**Memory card** - can store but not process data. e.g. a bank card with a magnetic stripe.
- The magnetic stripe can only store a simple security code, which can be read with a reader.
- Memory card + Other security mechanism like a PIN provides a greater security than just a password.
- Issues: requires special reader, token loss(physical), user dissatisfaction(inconvenient).

**Smart card** - contains within it an entire microprocessor.
`μP = processor + memory + I/O port` 
Modern Smartcard incorporate special circuit for cryptographic operation. such as:
1. To speed the task of encoding and decoding messages. 
2. Generating digital signatures to validate the information transferred.

Includes Three kind of memories. 
1. Read-only memory (ROM): the card number and the cardholder’s name 
2. Electrically erasable programmable ROM (EEPROM): holds application data and programs 
3. Random access memory (RAM): holds temporary data generated when applications are executed.
##### 3. Biometrics-Based Authentication
Attempts to authenticate an individual based on his or her unique characteristics.
- Fingerprints, geometry of hand, facial characteristics, retinal pattern - static X-stics
- Voiceprint, signature, body movement, - dynamic X-stics

- Biometrics is both more complex and expensive compared to passwords.
- User identification using biometrics includes:
	- Verification - analogous to logging in using memory card or smart card with a pin.
	- Identification - the individual uses the biometric sensor but presents no additional information.
		- The system then compares the presented template with the set of stored templates.

### Access Control
Is any hardware, software, or organizational administrative policy or procedure that grants or restricts access, monitors and records attempts to access, identifies users attempting to access, and determines whether access is authorized.
Access control is not only about users access. it also governs programs, processes, and other active **subjects** accessing files, data, and passive **objects**.

##### Types of AC
Note: the same security control can belong to multiple categories at once depending on what aspect of it you're looking at.
"Violation" = unwanted or unauthorized activity
1. **Preventative AC** - to stop unwanted or unauthorized activity from occurring. e.g. locks, alarm systems, security cameras
2. **Deterrent AC** - to discourage the violation of security policies. - Exact consequences in the event of an attempted or successful violation. e.g. Login warning banners, Visible security cameras, "no trespassing signs", Security guards
3. **Detective AC** - to discover a Violation after the fact. e.g. reviewing security camera footage, violation reports, incident investigations.
4. **Corrective AC** - deployed to restore systems to normal after Violation. Usually simple like terminating access or rebooting. e.g. IDS, antiviruses, business continuity planning etc.
5. **Recovery AC** - deployed to repair or restore resources, functionality after a Violation. More advanced than corrective. e.g. backups, failover/redundant systems, disaster recovery plans, database shadowing.
6. **Administrative AC** - policies defined by an Org to implement and enforce overall AC, e.g. security policies, separation of duties, background checks, security awareness training.
7. **Logical and technical AC** - hardware and software mechanisms to manage AC and provide protection for those resources and systems. e.g. firewalls, encryption, passwords, biometrics, access control lists (ACLs), IDS/IPS.
8. **Physical access control** - physical barriers deployed to prevent direct contact with systems. e.g. fences, locks, mantraps, security guards, badge readers, locked server rooms.

##### Access control policies
Can be embedded in an authorization database, dictate what types of access are permitted under what circumstances, and by whom. 4 Groups:
1. **Discretionary access control (DAC)** - Based on the identity of the requestor and on access rules stating what requestors are (or are not) allowed to do. e.g. google drive
2. **Mandatory access control (MAC)** - Based on comparing *security labels* (which indicate how sensitive or critical system resources are) with *security clearances* (which indicate which system entities are eligible to access certain resources). (e.g., Unclassified < Confidential < Secret < Top Secret).
3. **Role-based access control (RBAC)** - based on the roles that users have within the system and on rules stating what accesses are allowed to users in given roles.
4. **Attribute-based access control (ABAC)** - based on attributes of the user, the resource to be accessed, and current environmental conditions. 
	- Evaluates granular attributes across four dimensions: **Subject** (user department, clearance), **Resource** (file type, sensitivity), **Action** (read, modify), and **Environment** (time of day, network subnet, device health).

**Subject, Object and Access rights** 
Basic ACL(Access Control List) systems define three classes of subject, with different access rights for each class:
- **Owner**: The createor of the file. 
- **Group**: In addition to the privileges assigned to an owner, a named group of users may also be granted access rights, 
- **World**: The least amount of access is that granted to users who are able to access the system but are not included in the categories owner and group for this resource.

An access right describes the way in which a subject may access an object.
An access right could be:
- **Read**: Access includes the ability to copy or print.
- **Write**: User may add, modify, or delete data in a system resource.
- **Execute**: User may execute specified programs.
- **Delete**: User may delete certain system resources, such as files or records.
- **Create**: User may create new files, records, or fields.
- **Search**: User may list the files in a directory or otherwise search the directory.

**UNIX File Access Control**
- Every file is assigned an **owner** (user ID) and a **group** (initially the creator's primary group or the parent directory's group).
- Each file has **12 protection bits**, where **9 bits** define read (`r`), write (`w`), and execute (`x`) permissions for **Owner**, **Group**, and **Others (World)** (e.g., `d rwx r-x ---`).
- For **directories**, `r` allows listing contents, and `w` allows creating, renaming, or deleting files inside the directory.

# CH 7: Firewalls and Intrusion Detection
A gateway/ access server are designated buffer between any connected public and private network. - A device that separates a trusted from untrusted network.
It can be a router or a PC running a specialized software.

Firewalls are primarily designed to address network threats by permitting access to only valid traffic.
How to identify valid traffic? Being aware of intrusion techniques and attacks. Common attacks:
- **TCP SYN flood attacks**: A DoS attack randomly opens a number of TCP ports to slow CPU.
- **E-mail attacks**: A DoS attack that sends a random number of emails to a host. - makes it so that it can not send or receive legitimate emails.
- **CPU-intensive attacks**: A DoS attack that ties up system resources by using programs like Trojan Horses.
- **Teardrop**: Exploits an overlapping IP fragment implementation bug in various OS's.
- DNS poisoning: exploits the DNS server, causing server to return faulty IP addresses for queries.
- **UDP bomb**: causes the kernel of the host OS to crash by sending a field of illegal length in the packet header.
- **Man-in-the-middle attack**: an intruder intercepts traffic in transit.
- **Smurf attack**: Sends ICMP echo requests with a spoofed victim IP to a broadcast address so all hosts reply and flood the victim.
- **Spoof attack**: Forges a source address or identity in packets to impersonate a trusted host or hide the attacker's origin.
- **DDoS**: Distributed Denial of Service, where many compromised systems (a botnet) simultaneously flood a target to overwhelm it.
- **`Chargen` attack**: Exploits the Character Generator service (port 19) to generate and amplify traffic that floods a target's bandwidth or CPU.
- **Out of band attack**: Sends malformed or unexpected out-of-band (urgent) TCP data (e.g., `WinNuke`) to crash or hang vulnerable systems.

**Capabilities within the scope of a firewall:**
1. **Security monitoring:** Acts as a central point for logging and monitoring security-related events.
2. **VPN platform:** Can run `IPSec` to implement Virtual Private Networks (VPNs).
3. **Non-security Internet functions:** Serves as a convenient place for Network Address Translation (NAT) and network management tools that audit or log Internet usage.

### Types of firewall
3 types:
- Packet filtering/stateless filtering
- Stateful firewall
- DPI firewalls
##### Packet Filtering
AKA stateless filtering.
Applies a set of rules to each incoming or outgoing IP packet and then forwards or discards it.
Stateless packet filtering is easy to break because it only checks header info (source/destination IP and ports) one packet at a time, without tracking connection state or looking inside the actual data payload.

Because of this, attackers can bypass it by:
- IP spoofing: Faking a trusted source IP address in the packet header.
- Port abuse: Sending malicious traffic through an allowed port (e.g., port 80 or 443).
- Packet fragmentation / malformed packets: Splitting or crafting packets so header-only rules miss the attack.

This is easy to break, so **proxy servers** introduced.
- A proxy server is a server that sits between a client application and a real server.
	- It intercepts all requests to the real server to see if it can fulfill the request itself.
	- If not it forwards the request to the real server. - stops simple header-spoofing and payload tricks
	- Proxy servers are application based, slow and difficult to manage in large IP networks.

- A stateless firewall was introduced to add more flexibility and scalability to a network configuration.
	- It inspects network information based on source and destination address.
	- Inspection depth goes up to layer 3(network) of OSI model.
	- Filtering rules are based on information in a network packet:
		- Source IP
		- Destination IP
		- Source and Destination port
		- Protocols
		- Interface - Which interface of the firewall the packet came from or for which interface of the firewall the packet is destined.

Drawbacks:
- Complex to configure
- Prevent application-layer attacks.
- Susceptible to certain types of TCP/IP protocol attacks. 
- Do not support user authentication of connections.

##### Stateful firewall
Limits network information from a source to a destination based on the:
1. Destination and source IP addresses, and
2. Source and destination TCP/UDP ports.

Stateful firewalls tracks connection state (like TCP handshakes, sequence numbers, and open sessions) using IP addresses, ports, and transport headers to check for protocol anomalies. 
- Works better to stop a DoS attack than a proxy/packet filter.
- Packets are inspected up to layer 4(transport) of the OSI model.

Downsides:
- Complexity and cost of implementation - main
- Any other downsides are mostly related with its complexity.

##### Deep Packet layer Inspection(DPI)
- DPI evaluates the data part (payload) as well as the header of a packet.
- All 7 layers of OSI.
- Tries weeding out any non-compliance to protocol, spam, viruses, intrusions, and any other defined criteria to block the packet from passing through the inspection point.
- The firewall inspects network information from a source to a destination based on the: 
	1. Destination and source IP addresses,
	2. Source and destination TCP/UDP ports.

This type of inspection also ensures that: 
1. The packets conform to the protocol 
2. The packets conform to specifications 
3. The packets are not application attacks 
4. The integrity of the data flow between any TCP/IP devices.

ASIC-based network firewalls 
- Use hardware circuits specifically built to perform security enforcement. 
- much faster than their software-only counterparts.

#### Hardware Vs. Software firewalls
**Hardware Firewalls** 
- Uses a PC-like appliance to run software that blocks unwanted outside traffic.
- The admin puts various rules into the appliance:
	- To block all incoming traffic from particular top level domains (e.g. Country codes like .et)
	- To run Microsoft RDC to assist users on another network.

Advantages:
- Updating with new rules to prevent evolving threats
- Hacks and malware is straightforward
- Delivered with additional security features

**Software Firewall** 
- Uses a combination of port filtering, stateful packet inspection and application level filtering.
- Know what application is attempting to make a connection with the Internet or the protocols that should be used.

**Factors to consider (HW vs. SW)** 
1. HW firewalls are more costly - usually sold based on user count.
2. Web servers should be protected by a firewall installed on other device rather than the server itself. More likely to stop an attack before it reaches the server.
3. Administration: SW firewall installed on each user should be configured according to the needs of each user and this can be time-consuming and complicated.

### Intrusion Detection Systems
Passive solutions to protect a system like Firewalls, VPNs and encryption techniques aren't enough.
Enter the Proactive method IDS:
- **Intrusion** is when someone tries to break into, mis, or exploit a system.
- Two types of potential intruders:
	1. Inside Intruder
	2. Outside Intruder - aka Crackers

IDS, is used to detect whether someone is trying to exploit a system. It has 2 main components:
1. IDS sensors - SW and HW used to collect and analyze network traffic. 2 Types:
	- A Network IDS - can be embedded in a networking device, as standalone or as a module.
	- A host IDS - a server specific agent that runs on a server with a minimum of overhead to monitor the OS and applications residing on the server, such as HTTP, SMTP and FTP.
2. IDS management - acts as the collection point for alerts and performs network configuration and deployment services.
	- Purpose an ID - to trigger alarms when suspicious activity that violates the security policy happens.

A critical aspect when configuring an IDS is to minimize False Negatives(FN) and False Positives (FP).
A **signature** can be best described as a set of events and patterns that is recognized from a protocol-decoded packet.
- It is the way define an alarm-firing condition when offending traffic is seen.

What are the main reasons for FN to occur? 
1. The sensor lacking the latest signatures. 
2. A software defect in the sensor

The process of updating the IDS configuration is a continuous activity.
- *Is it possible to have an algorithm that completely eliminates FN and FP?* (No, reducing one usually increases the other, so there is always a trade-off.)

IDSs may be:
1. **Signature-Based IDSs**: Monitors network traffic and sends an alarm if a known malicious event is happening by comparing the data flow against a database of known attack patterns.
	- Types of signature-based IDSs:
		1. Simple and stateful pattern matching
		2. Protocol decode-based analysis
		3. Heuristic-based analysis
2. **Policy-Based IDSs**: Monitors traffic against a predefined set of security policies (rules specifying allowed or forbidden behavior) and triggers an alarm whenever a policy is violated.
3. **Anomaly-Based IDSs**: Establishes a baseline of normal network or user behavior and triggers an alarm when activity deviates significantly from that baseline, enabling detection of unknown or zero-day attacks (though often with higher false positives).

