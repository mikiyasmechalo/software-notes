---
title: Distributed Systems
teacher: Felix Edisa
---
# CH 01: Introduction

 The organization of a (a) centralized, (b) decentralized, and ( c) distributeed system, according to various popular sources.
![[Pasted image 20261026175725.png]]

> When does a decentralized system become distributed? how many new links?

If we think of a networked computer system as a collection of computers connected in a network, we can ask ourselves how these computers even became connected to each other in the first place.
There are roughly two views:-
- **Integrative view**: connecting existing networked computer systems into a larger a system.
	- when services running on a system need to be made available to users and applications that were not thought of before.
	- e.g. integrating financial services with project management services in a single organization.

- **Expansive view**: an existing networked computer systems is extended with additional computers.
	- most often related to the field of distributed systems.
	-  It entails expanding a system with computers to hold resources close to where those resources are needed.
	- An expansion may also be driven by the need to improve dependability, in case of failure.
	- e.g. adding a web interface for a system for a remote uses & applications.
- The distinction between an integrative and an expansive view is not a clear-cut.
- In both cases, we see that the networked system runs services, where each service is implemented as a collection of processes and resources spread across multiple computers. 
- The two views lead to a natural distinction between two types of networked computer systems:

- A **decentralized system** is a networked computer system in which processes and resources are *necessarily* spread across multiple computers.
	- No single point of control.
	- They come to being because we want to connect systems, yet may be hindered by administrative boundaries. (Integrative view)
	- e.g. distributed ledger/blockchain. -  is a decentralized system in which processes and resources are, necessarily spread across multiple computers, in this case due to lack of trust (participating parties do not trust each other enough to set up simple schemes for collaboration).
	- e.g. systems that are naturally geographically dispersed, like powerplants, traffic lights, satellites. Here, the necessity for spreading processes and resources comes from a spatial argument.

- A **distributed system** is a networked computer system in which processes and resources are *sufficiently* spread across multiple computers.
	- Emphasizes system-wide integration.
	- e.g. an email service like Gmail, the user configures a specific mail client with incoming and outgoing server. while it seems there are only 2 computers handling those servers in the backend, in reality the Gmail service is implemented and spread across many computers to ensure scalability & fault tolerance. BUT this fact is highly transparent to the user.
	- e.g. A CDN, usually have a lot of servers worldwide., the user is transparently redirected to a nearby server that holds all or part of the content of that Website. The user knows nothing about what is going on behind the scenes. (transparency)
		- and also, that content is not copied to all servers, yet only to where it makes sense, that is, "*sufficiently*" and for reasons of performance, and also dependability.
	- e.g. NAS - any authorized device, and as such can offer services like shared storage, automated backups, streaming media, and so on. "Sharing" is the key point here, where and how the shared files are stored is hidden (i.e., the distribution is transparent).
		- Assuming that sharing files is the goal, then we see that indeed a NAS can provide sufficient spreading of processes and resources.

#### Some common misconceptions
**"Centralized solutions do not scale"** 
-  a difference should be made between logical and physical designs.
- A logically centralized solution can be implemented in a highly scalable distributed manner.

e.g. *Domain Name System (DNS)* 
- *Logically*, DNS is organized as a huge tree, where each path from the root to a leaf node represents a fully qualified name, such as www.distributed-systems.net.
- *Physically* massively distributed - the root node is implemented by 13 different root servers, each server, in turn, implemented as a large cluster computer.
- Decentralized across multiple organizations

**"Centralized solutions have a single point of failure"** 
Generally not true (e.g., the root of DNS). 
and even then, sometimes a single point of failure is often:
- easier to manage
- easier to make more robust

**Common misconceptions exist regarding:** 
- Scalability
- Fault tolerance
- Security

Notes:
- Distributed and decentralized systems suffer almost continuously from partial failures.
	- some resource or process may not operate as expected, and discovering that failure might take some time. while, they are preferably masked from the user.
	- participating nodes, processes, resources, and so on, come and go. This makes these systems highly dynamic, in turn requiring forms of automated management and maintenance, in turn increasing the complexity.
 - In principle, the less spreading, the better. Yet at the same time, we need to realize that spreading is sometimes truly necessary, as illustrated by the examples of decentralized systems.


## Design Goals
Just because it is possible to build distributed systems does not necessarily mean that it is a good idea.
Six(the last two added in later books) important goals that should be met to make building a distributed system worth the effort:
### 1. Resource sharing
 - Efficient use of distributed hardware and software resources.
- Resources can be virtually anything, but typical examples include peripherals, storage facilities, data, files, services, and networks.
- Many reasons to want this:- Economics, easier to collaborate and exchange information.
- Resource sharing in distributed systems is also illustrated by the success of file-sharing peer-to-peer networks like BitTorrent.
- Seamless integration of resource-sharing facilities in a networked environment is also now commonplace. e.g. shared folders over LAN

### 2. Distribution transparency
- to hide the fact that its processes and resources are physically distributed across multiple computers, possibly separated by large distances. (Complex.)
- achieving distribution transparency is realized through what is known as middleware.
- what applications get to see is the same interface everywhere, whereas behind that interface, where and how processes and resources are and how they are accessed is kept transparent.
- *Types of Transparency*: (object can be a process or resource)
	- Access - Hide differences in data representation and how an object is accessed.
	- Location - Hide where an object is located
	- Relocation - Hide that an object may be moved to another location while in use.
	- Migration - Hide that an object may move to another location
	- Replication - Hide that an object is replicated
	- Concurrency - Hide that an object may be shared by several independent users
	- Failure - Hide the failure and recovery of an object
- Although distribution transparency is generally considered preferable for any distributed system, there are situations in which blindly attempting to hide all distribution aspects from users is not a good idea. So, it should be considered together with other issues such as performance and comprehensibility.
- Completely hiding failures of networks and nodes is (theoretically and practically) impossible, You cannot distinguish a slow computer from a failing one.

### 3. Openness
- offers components that can easily be used by, or integrated into other systems.
- A general approach is to define services through interfaces using an Interface Definition Language (IDL).
- *Interoperability* - how well components made by different manufacturers can co-exist by merely relying on each other's services as specified in the common standard.
- *Portability* - the extent an application developed for a distributed system A can be executed without modification on another system B that implements the same interfaces.
- an open distributed system should also be *extensible*. (easy to add/replace components).

**Policies versus Mechanisms** 
Policies 
- Consistency of client-cached data 
- Allowed operations for downloaded code 
- QoS adaptation to bandwidth changes 

Mechanisms 
- Dynamic caching policies 
- Support for varying trust levels 
- Adjustable QoS per data stream

### 4. Dependability
- degree to that a computer can be relied upon to operate as expected.
- In DS this is more intricate due to partial failures. In fact, one should assume that at any time, there are always partial failures occurring.
- An important goal of distributed systems is to mask those failures, as well as mask the recovery from those failures. AKA ***Fault Tolerance***.
- Dependability covers several requirements for DSs including:
	- *Availability*: system is ready to be used immediately. probability that the system is operating correctly at any given moment.
	- *Reliability*: the system runs continuously and without failure. Defined in terms of a time interval instead of an instant in time. High availability != High reliability.
		- a system that goes down for one millisecond every hour has high availability (99.999) but is unreliable.
		- a system that never crashes but is shut down for 2 specific weeks in august has a 96% availability but is highly reliable.
	- *Safety*: when a system fails to operate correctly, no catastrophic events happen.
		- e.g. control systems for a nuclear power plant are required to provide a high degree of safety, since a small failure could be disastrous.
	- *Maintainability*: how easy a failed system can be repaired. 
		- a highly maintainable system may also show a high degree of availability, especially maintenance is automatic (easier said than done).

Traditionally Fault-tolerance has been related to the following 3 metrics:
1. ***Mean Time To Failure (MTTF)***: The average time until a component fails.
2. ***Mean Time To Repair (MTTR)***: The average time needed to repair a component.
3. ***Mean Time Between Failures (MTBF)***: MTBF+MTTR

Note that these metrics make sense only if we have an accurate notion of what a failure actually is. (identifying the occurrence of a failure may not be so obvious).

##### Faults, Errors, Failures
A system is said to *fail* when it cannot meet its promises.
In DS, the system has failed when one or more of the services it provides cannot be (completely) provided.

An *error* is a part of a system’s state that may lead to a failure.
e.g. for packets, it is expected that some may be damaged (the receiver may incorrectly sense a bit value (e.g., reading a 1 instead of a 0), or may even be unable to detect that something has arrived)

The cause of an error is called a *fault*.
e.g., a wrong or bad transmission medium may easily cause packets to be damaged (easy to fix). but transmission errors may also be caused by bad weather conditions, in wireless networks.
- for a program w/c crashed by a buggy code (a programming error), the cause is a programmer.

**Handling faults**

| **Term**          | **Description**                                                         | **Example**                                                                  |
| ----------------- | ----------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| Fault prevention  | Prevent the occurrence of a fault                                       | Don’t hire sloppy programmers                                                |
| Fault tolerance   | Build a component and make it mask the occurrence of a fault            | Build each component by two independent programmers                          |
| Fault removal     | Reduce the presence, number, or seriousness of a fault                  | Get rid of sloppy programmers                                                |
| Fault forecasting | Estimate current presence, future incidence, and consequences of faults | Estimate how a recruiter is doing when it comes to hiring sloppy programmers |

Building dependable systems closely relates to controlling faults. Important for DS is **Fault tolerance**, meaning that a system can provide its services even in the presence of faults.
- e.g. applying error correcting codes for transmitting packets.

**Faults Types** 
- *Transient Faults* - occur once then disappear. If the operation is repeated the fault goes away.
	- e.g. A dropped network packet, a temporary deadlock conflict
- *Intermittent Fault* - occurs then vanishes on its own accord, then re-appears and so on.
	- e.g. a loose connector. are difficult to diagnose.
- *Permanent Fault* - continues to exist until the faulty component is replaced. 
	- e.g. bugs, burnt-out chips, disk-head crashes.

### 5. Security
A distributed system that is not secure, is not dependable. 
A special attention is needed to ensure *confidentiality* and *integrity*, both of which are directly coupled to authorized disclosure and access of information and resources.

- **Authorization** is done by checking whether an identified entity has proper *access rights*.
	- this means that the system should know it is indeed dealing with the proper entity. 
- **Authentication**: verifying the *correctness* of a claimed identity. Equally important is the notion of *trust*. 
	- since if a not trust worthy person is authenticated, proper authorization may limit any damage that person can cause.
- **Trust**: one entity can be assured that another will perform particular actions according to a specific expectation

**Key elements needed to understand security** 
Security in distributed systems is all about encrypting and decrypting data using security keys. (Cryptography).
The easiest way of considering a security key K is to see it as a function operating on some data. `K(data)` -> K operates on data.

There are two ways of encrypting and decrypting data. 
In a ***symmetric cryptosystem***, encryption and decryption takes place with a single key. $E_K (data)$ 
- If $\text{data} = D_K (E_K (\text{data}))~ then ~D_K = E_K$ 
The key will need to be kept secret by all parties that are authorized to encrypt or decrypt data.

In an ***asymmetric cryptosystem***, the keys used for encryption and decryption are different. 
In particular, there is a *public key* PK that can be used by anyone, and a *secret key* SK that is, as its name suggests, to be kept secret. Asymmetric cryptosystems are also called *public-key systems*.

**2 Ways to Use Asymmetric Cryptosystems** 
Encryption and decryption in public-key systems can be used in two, fundamentally different ways:
1. **Confidentiality (Encryption):** If Alice wants to encrypt data that only Bob can read, she uses Bob's public key `PKB`, producing `PKB(data)`. Only Bob, who holds the matching secret key `SKB`, can decrypt it via `SKB(PKB(data))` → `data`.  > PKB = public key bob

2. **Digital Signatures (Authentication):** To prove data came from Alice, she encrypts it with her secret key `SKA`, producing `SKA(data)`. Anyone with her public key `PKA` can decrypt it; successful decryption proves Alice (the sole holder of `SKA`) endorsed the data.
> Assumption: Alice is the only one holding `SKA`.

In Practice, Digital signature is generally more efficient to implement by a **Hash Function (H)**. 
When operating on some data `H(data)` always returns a fixed length string, regardless of length of the data. Any change to the data data* will result in a different hash value `H(data*)`.

And given a hash value H, it is computationally impossible in practice to discover the original data.

So,  Alice computes `sig = SKA(H(data))` as her signature, and tells Bob about data, H and sig. Bob, in turn, can then verify that signature by computing `PKA(sig)` and verifying that it matches the value `H(data)`.

$[data, H(data) ? = PK_{alice}(sgn)] = [data, H, sgn = SK_{alice}(H(data))]$ 
          Check by bob                                      Sent by Alice

Cryptography is also used to realize secure distributed data structures like the *Blockchain*. w/c is a chain of blocks (B), in w/c the basic idea is: hash the data in $B_i$ and place it in $B_{i+1}$ and so on, so that if an attacker tries to modify $B_i$ it would also have to change the hash value in $B_{i+1}$, but $B_{i+2}$  also contains $B_{i+1}$ and so on so it would be practically impossible to change all successive blocks.

Cryptography is also used for another important mechanism in distributed systems: delegating access rights. and many more applications.

### 6. Scalability
Scalability of a system can be measured along at least three different dimensions.
- **Size scalability**: we can easily add more users and resources to the system without any noticeable loss of performance.
- **Geographical scalability**: users and resources may lie far apart but the fact that communication delays may be significant is hardly noticeable.
- **Administrative scalability**: a system can still be easily managed even if it spans many independent administrative organizations.

#### Size scalability
If more users or resources need to be supported, we are often confronted with the limitations of centralized services. e.g. many services are centralized in the sense that they are implemented by a single *server* running on a specific machine in a distributed system.

In this case, there are essentially three root causes for becoming a bottleneck:
- The computational capacity, limited by the CPUs, even a modern high-end system will eventually run into problems if the number of requests increases beyond a certain point.
- The storage capacity, including the I/O transfer rate, e.g. a poorly designed centralized search engine. much of the processing time will be determined by the relatively slow disk accesses and transfer of data between disk and main memory.
	- adding more or higher-speed disks will prove not to be a sustainable solution.
- The network between the user and the centralized service, e.g. a video-on-demand service that needs to stream high-quality video to multiple users., it may hit the limits of the network capacity of its own outgoing transmission lines.

**Analyzing size scalability** 
(More detailed Explanation) [[Size Scalability Analysis]] 
At a conceptual level, a centralized service can be modeled as the simple queuing.
Often, we may assume that the queue has an infinite capacity, meaning that there is no restriction on the number of requests that can be accepted for further processing.
Strictly speaking, this means that the arrival rate of requests is not influenced by what is currently in the queue or being processed.

To understand how the system behaves over time, we determine the probability $p_k$ that exactly $k$ requests are in the system (either waiting in line or actively being serviced) at steady state.
The fraction of time $p_k$ that there are k requests in the system is equal to:
$$p_k=(1-\frac{\lambda}{μ})(\frac{\lambda}{μ})^k$$ 
Where:
- $\lambda$ - is the arrival rate of requests in r/sec
- μ - is the processing capacity of the service in r/sec

If we define the *utilization* U of a service as the fraction of time that it is busy, then clearly, $\frac λ μ$ 
$$U = \sum_{k> 0} p_k = 1 − p_0 = \frac λ μ ~~~~~~~~~~⇒ p_k = (1 − U)U^k$$ 
- If $\lambda < \mu$ ($U < 1$), the system reaches a stable equilibrium. The server can, on average, clear requests faster than they arrive.
- If $\lambda \ge \mu$ ($U \ge 1$), the queue grows toward infinity over time; steady state does not exist.

We can then compute the *average number $\bar N$ of requests in the system* as
$$\bar N = \sum_{k\geq0}k\times p_k = \sum_{k\geq0}k\times(1-U)U^k = (1-U)\sum_{k\geq0}k\times U^k = \frac{(1-U)U}{(1-U)^2}=\frac{U}{1-U}$$

What we are truly interested in, is the response time R: how long does it take before the service to process a request, including the time spent in the queue.

To that end, we need the *average throughput* X. Throughput represents completed requests per second. The server works at capacity $\mu$ only when busy (fraction $U$), and at rate $0$ when idle (fraction $1 - U$):
$$X = U · μ  + (1 − U) · 0 = \frac λ μ · μ = λ$$
- $U · μ$ - server at work
- $(1-U)·0$ - server at idle

*Little's Law* is a fundamental operational theorem stating that the average number of items in a stationary queueing system equals the arrival/throughput rate multiplied by the average time an item spends in the system:
Using Little’s formula, we can then derive the response time as:
$$\bar{N} = X \cdot R = \lambda \cdot R \implies R = \frac{\bar{N}}{\lambda}$$
Substituting $\bar{N} = \frac{U}{1 - U}$ and $U = \frac{\lambda}{\mu}$:
$$R = \frac{\frac{\lambda / \mu}{1 - U}}{\lambda} = \frac{1}{\mu(1 - U)}$$
Because the raw service time for an isolated request is $S = \frac{1}{\mu}$, we substitute $S$ directly into the equation:
$$R = \frac{S}{1 - U} \implies \frac{R}{S} = \frac{1}{1 - U}$$

**Note**
>if U is small, the response- to-service time ratio(delay penalty) is close to 1, meaning that a request is virtually instantly processed, and at the maximum speed possible.

>However, as soon as the utilization comes closer to 1, we see that the response-to-server time ratio quickly increases to very high values, effectively meaning that the system is coming close to a grinding halt. 
>This is where we see scalability problems emerge.

From this simple model, we can see that the only solution is bringing down the service time S.

```
R/S (Latency Multiplier)
     |
 20x |                                       *
     |                                      *
 10x |                                    *
     |                                 *
  5x |                             *
  2x |                   *
  1x | * * * * * * * * *
     +-----------------------------------------
       0%       50%            80%   90%   99%  100%
                        Utilization (U)
```

#### Geographical scalability
One of the main reasons why it is still difficult to scale existing distributed systems that were designed for LANs is that many of them are based on *synchronous communication*.
- w/c means, a party requesting a service (a client) blocks until a reply is sent back from server.
-  This approach generally works fine in LANs, where communication between two machines is often at worst a few hundred microseconds. 
- However, in a wide-area system, the inter-process communication may be hundreds of milliseconds.

Another problem that hinders geographical scalability is that communication in WANs is inherently much less *reliable* than in LANs.
- we generally also need to deal with limited bandwidth.
- the effect: solutions developed for LANs cannot always be easily ported to a wide-area system.

Yet another issue in WA systems is that we generally have only very limited facilities for multipoint comms. In WA systems, we need to develop separate services such as naming and directory services and also make themselves scalable.

#### Administrative scalability
- how to scale a distributed system across multiple, independent administrative domains.
- A major problem that needs to be solved is that of conflicting policies regarding resource usage (and payment), management, and security.

E.g. Scientists have been seeking solutions to share expensive equipment through computational grids, which construct a global decentralized system as a federation of local distributed systems.
- **Trust within a Domain**: Users trust their system administrators because components are tested and certified, and measures are taken to prevent tampering within a single domain.
- **Lack of Trust across Domains**: This trust does not naturally extend across domain boundaries.
- **Security Measures for Expanding Distributed Systems**:
	- Protect the distributed system against malicious attacks from the new domain (e.g., limited access, restricted resources).
	- Protect the new domain against potential threats from the distributed system (e.g., foreign code downloading, unauthorized access).

- As a counterexample of distributed systems spanning multiple administrative domains that apparently do not suffer from administrative scalability problems, consider modern file-sharing peer-to-peer networks. 
- A more modern application (that has yet to prove itself in terms of scalability) are blockchains. 
- What these decentralized systems have in common is that end users, and not administrative entities, collaborate to keep the system up and running. 

#### Scaling techniques
In most cases, scalability problems in distributed systems appear as performance problems caused by limited capacity of servers and network.
Simply improving their capacity (e.g., by increasing memory, upgrading CPUs, or replacing network modules) is often a solution, referred to as **scaling up**.

When it comes to scaling out, that is, expanding the distributed system by essentially deploying more machines, there are basically only three techniques we can apply: *hiding communication latencies*, *distribution of work*, and *replication*.

**Hiding communication latencies**
- applicable in the case of geographical scalability.
- The idea: try to avoid waiting for responses to remote-server requests as much as possible.
- e.g. when a s service has been requested at a remote machine, an alternative to waiting for a reply is to do another useful work at the requester's side.
- Essentially, constructing the requesting application to use only Asynchronous communication.

- However some applications just can't make use of async communication, e.g. interactive applications. 
- In such cases a better solution is to reduce the overall communication. e.g. moving some part of the computation that would be done on the server to the client instead.
	- a good example is checking for syntactic errors on a Form.

**Partitioning and Distribution** 
Involves taking a component or other resource, splitting it into smaller parts, and subsequently spreading those parts across the system.
- A good example of partitioning and distribution is the DNS. The DNS name space is hierarchically organized into a tree of domains, which are divided into nonoverlapping zones.
	- The names in each zone are handled by a single name server. (Z1, Z2, Z3)
	- To resolve a hostname into a network address (such as flits.cs.vu.nl), a query moves down the hierarchy: higher-level zone servers successively direct the request to lower-level servers until the authoritative server returns the host's actual IP address.

- As another example, consider the World Wide Web. The Web is physically partitioned and distributed across a few hundreds of millions of servers, each handling often a number of Websites, or parts of Websites. 
- It is only because of this distribution of documents that the Web has been capable of scaling to its current size.

**Replication** 
Considering that scalability problems often appear in the form of performance degradation, it is generally a good idea to actually replicate components or resources, etc., across a distributed system.
Replication not only increases availability, but also helps to balance the load between com- ponents, leading to better performance.
Moreover, in geographically widely dispersed systems, having a copy nearby can hide much of the communication latency problems mentioned before.

**Caching** 
A special form of replication, although the distinction between the two is often hard to make or even artificial.
In contrast to replication, caching is a decision made by the client of a resource and not by the owner of a resource.

*Drawbacks to caching and replication* 
- Caching and replication leads to consistency problems.
- To what extent inconsistencies can be tolerated depends on the usage of a resource.
	- e.g. a regular website vs a e-shop or a bidding website.
- The problem with strong consistency is that an update must be immediately propagated to all other copies.
- If two operations happen concurrently, a race condition occurs.
- The "Global Ordering Problem" - all replicas must execute conflicting operations in the exact same sequence, but we have no shared physical clock, there is overhead & bottlenecks on comms.

If we can tolerate inconsistencies, we may reduce the need for global synchronization, but tolerating inconsistencies is application dependent.


Comparing scaling techniques:
1. **Size (Easiest):** Solved with money, just upgrade or add more hardware.
2. **Geographical (Harder):** Bound by physics, network latency forces data replication, which creates complex consistency conflicts.
3. **Administrative (Hardest):** Bound by humans, code and hardware cannot resolve politics, differing laws, or lack of trust across organizations.

**1.3 Classification of distributed systems** // It looks like we skipped this part 

# CH 2: Architectural Styles
An architectural style defines the logical organization of a distributed system into software components. 
It specifies: 
- Components - a modular unit with well-defined interface and is replaced within its environment.
	- Replacement can happen while the system is running.
- Connections between components
	- "Connector" - mediates communication, coordination and cooperation among components. e.g. RPC, message passing, streaming data.
- Data exchanged
- Overall system configuration

## Layered Architectures
Components are organized into layers. A component at layer $L_j$ can make a **downcall** to a lower layer $L_i$ ($i < j$). 
Responses are typically returned upward. Only in special cases will an upcall be made to a higher layer.
- It promotes modularity and separation of concerns.
- Simplifies maintenance and replacement of components.

![[Pasted image 20261216125608.png|468]]
**Pure Layered Organization** 
- Components are strictly stacked in layers. 
- Only downcalls to the next lower layer are allowed.
- Commonly used in network communication stacks (e.g., TCP/IP).

**Mixed Layered Organization** 
- A higher-level component may call multiple lower layers. 
- Example: an application calls both OS libraries and math libraries.
- Adds flexibility but slightly weakens strict modularity.

**Layered Organization with Upcalls** 
- Lower layers can make upcalls to higher layers. 
- Used for event notification.
- Example: OS signaling an event (e.g., I/O completion) to an application.

##### Layered communication protocols
 It is important to understand the difference between a service offered by a layer, the interface by which that service is made available, and the protocol that a layer implements to establish communication.
 
- **Interfaces** - The set of functions and constants exposed to the application.
- **Service** - The function the layer provides, that is described by the interface
- **Protocol** - Rules followed to implement the service. e.g. TCP - ensures data integrity and ordering. It is hidden from the app, it just uses the interface.
 
##### Application Layering
The logical layering of applications.
Large distributed applications often follow a layered architecture.
Layering helps separate concerns and organize complex functionality.

Logical Levels 
- **Application-interface level**: Interacts with users or external applications. 
- **Processing level**: Core functionality of the application. 
	- e.g. query generator, HTML generator, different algorithms
- **Data level**: Handles database or file system access.

## Service Oriented Architectures
One of the major drawbacks of layered architecture is the often strong dependency between different layers.
Service-oriented approach: Looser organization into independent **entities**, each encapsulating a service.
- Entities may be called services, objects, or microservices., what have in common is that the service is executed as a separate process (or thread).
- Running separately improves modularity, though dependencies may still exist.

#### Object based Architectural Style
Each object corresponds to a component, and these components are connected through a procedure-call mechanism.
A procedure call can also take place over a network. Location can be transparent to the caller.
- Objects encapsulate data(state) and methods
- Object *interfaces* conceal implementation details
- Objects can be replaced if interfaces remain consistent

**Remote / Distributed Objects** 
The separation between interfaces and the objects implementing these interfaces allows us to place an interface at one machine, while the object itself resides on another machine.
- Client binds via a **proxy** 
- Proxy packs method calls into messages and unpacks replies for the client
- Incoming invocation requests are first passed to a server stub, which unpacks them to make method invocations at the object’s interface at the server.
- The server stub(**skeleton**) is also responsible for packing return values into a message, and forwarding these reply messages to the client-side proxy.


#### Microservice architectural style
Microservices build on object-based architectures by encapsulating services into independent units. The service as a whole is realized as a self-contained entity.
- Each microservice runs as a separate (network) process.
- Implementation can be a remote object but it’s not required. 
- No strict size definition, but modularization is key. 
- Microservices can be deployed across edge/fog infrastructures

A microservice truly represents a separate, independent service.

In a SOA, a distributed application or system is essentially constructed as a composition of many services.
A difference (although not strict) with microservices is that not all of the composited services may belong to the same administrative organization.

#### RESTful Architectures
**(Resource-based architectures)** 
One of the problems with service composition is that connecting various components can easily turn into an integration nightmare.
As an alternative, one can also view a distributed system as a huge collection of resources that are individually managed by components. 
Resources may be added or removed by (remote) applications, and likewise can be retrieved or modified.

Representational State Transfer (REST) characteristics:
- Resources are identified through a single naming scheme. 
- All services offer the same interface (max 4 operations(PUT, POST, GET, DELET)). 
- Messages are fully self-described. 
- Services do not retain state after operation execution. (Stateless Execution)
	- Each request is independent and contains all necessary information.

**Strength**: Simplicity, uniform interface, HTTP-based. 
**Limitation**: Difficult for complex communication (e.g., distributed transactions). 
Best fit: Simple integration schemes.


#### Publish-Subscribe Architectures
A strong separation between *processing* and *coordination*. 
To view a system as a collection of autonomously operating processes. Loose coupling between processes.

**Two Dimensions of Coupling** 
- Temporal coupling: Processes must be active at same time 
- Referential coupling: Processes explicitly reference each other

Table: Examples of different forms of coordination.

|                         | Temporary coupled | Temporally decoupled |
| ----------------------- | ----------------- | -------------------- |
| Referentially coupled   | Direct            | Mailbox              |
| Referentially decoupled | Event-based       | Shared data space    |

- **Direct coordination** (Temporally & Referentially coupled): Processes must know each other's names/identifiers and both be running at the same time to communicate (e.g., a phone call).
- **Mailbox coordination** (Temporally decoupled, Referentially coupled): Processes do not need to be active simultaneously; they exchange messages by sending them to an explicitly addressed mailbox.
- **Event-based coordination** (Temporally coupled, Referentially decoupled): Processes do not reference each other directly. Instead, they publish event notifications and subscribe to specific types (matched via an event bus), generally requiring subscribers to be running when an event is published.
- **Shared data space** (Temporally & Referentially decoupled): Processes communicate through structured records (tuples) using associative search patterns to retrieve or extract matching data. Often combined with event-based coordination in **publish-subscribe** architectures to notify subscribers when matching tuples are inserted.

![[Pasted image 20261216141640.png|436]]
Event Bus -> Publishers send events to a central bus, Subscribers receive only relevant events

**Linda Tuple spaces** 
programming model developed in the 1980s. Shared data space is called a *tuple space*.
Tuple space supports concurrent access by multiple processes.
Operations: (t is a template)
- `out(t)`: add tuple t to the space 
- `in(t)`: remove tuple matching t (blocking) 
- `rd(t)`: read a copy of tuple matching t (blocking) 

Tuple space is modeled as a multiset; multiple copies of the same tuple can exist


## Middleware and distributed systems
In a sense, middleware is the same to a distributed system as what an operating system is to a computer: a manager of resources offering its ap- plications to efficiently share and deploy those resources across a network.
Next to resource management, it offers services that can also be found in most operating systems, including:
- Facilities for interapplication communication.
- Security services.
- Accounting services.
- Masking of and recovery from failures.

#### Middleware organization
**Wrapper** 
A wrapper or **adapter** is a special component that offers an interface acceptable to a client application, of which the functions are transformed into those available at the component.
Solves the problem of incompatible interfaces.
Not scalable. - with N applications we would, in theory, need to develop N × (N − 1) = $O(N^2)$ wrappers.

**Broker** 
Logically a centralized component that handles all the accesses between different applications.
- *Message broker* - apps send requests to broker saying what they need, the broker contacts the appropriate apps, possibly combining and transforming the data and replies to the requester.

Because a broker offers a single interface to each application, we now need at most 2N = O(N) wrappers instead of $O(N^2)$.
![[Pasted image 20261216145138.png|509]]

**Interceptors** 
A software construct that will break the usual flow of control and allow other (application specific) code to be executed.

## Centralized system architectures
Let's see how distributed systems are actually organized by considering where software components are placed.
Deciding on software components, their interaction, and their placement leads to an instance of a software architecture, also known as a **system architecture**.
##### Simple client-server architecture
Processes in a distributed system are divided into two (possibly overlapping) groups.
- A **server** is a process implementing a specific service, for example, a file system service or a database service. 
- A **client** is a process that requests a service from a server by sending it a request and subsequently waiting for the server’s reply.
This client-server interaction is also known as **request-reply behavior**.
- C sends the operation oper and waits for the response from S.

When an operation can be repeated multiple times without harm, it is said to be **idempotent**.

##### Multi-tiered Centralized Architectures
- Single-tier: Dumb terminal + mainframe 
- Two-tier: Client + single server 
- Three-tier: Separate layers on different machines 

Used in many traditional organizations

![[Pasted image 20261216151340.png|578]]

### Alternative organizations 
- **Vertical distribution** - Comes from dividing distributed applications into three logical layers, and running the components from each layer on a different server (machine). 
- **Horizontal distribution** - A client or server may be physically split up into logically equivalent parts, but each part is operating on its own share of the complete data set. 
- **Peer-to-peer architectures** - Processes are all equal: the functions that need to be carried out are represented by every process ⇒ each process will act as a client and a server at the same time (i.e., acting as a servant).

##### Structured P2P
The essence is to make use of a semantic-free index: each data item is uniquely associated with a key, in turn used as an index. Common practice is to use a hash function.
- key(data item) = hash(data item’s value). 
- P2P system now responsible for storing (key,value) pairs.

##### Unstructured P2P 
Each node maintains an ad hoc list of neighbors. The resulting overlay resembles a random graph: an edge ⟨u, v ⟩ exists only with a certain probability $P[⟨u, v ⟩]$. 
**Searching** 
- **Flooding**: issuing node u passes request for d to all neighbors. Request is ignored when receiving node had seen it before. Otherwise, v searches locally for d (recursively). May be limited by a Time-To-Live: a maximum number of hops. 
- **Random walk**: issuing node u passes request for d to randomly chosen neighbor, v . If v does not have d, it forwards request to one of its randomly chosen neighbors, and so on.

### Cloud computing
Make a distinction between four layers 
- **Hardware**: Processors, routers, power and cooling systems. Customers normally never get to see these. 
- **Infrastructure**: Deploys virtualization techniques. Evolves around allocating and managing virtual storage devices and virtual servers. 
- **Platform**: Provides higher-level abstractions for storage and such. Example: Amazon S3
- **Application**: Actual applications, such as office suites (text processors, spreadsheet applications, presentation applications). 

**Edge-server architecture** 
Essence -> Systems deployed on the Internet where servers are placed at the edge of the network: the boundary between enterprise networks and the actual Internet.

Why? Mainly latency and bandwidth: Especially important for certain real-time applications, such as augmented/virtual reality applications.

# CH 3: Processes
## Threads
Although processes form a building block in distributed systems, practice indicates that the granularity of *processes* as provided by the operating systems on which distributed systems are built is not sufficient.
Threads offer a finer granularity which makes building distributed applications easier and also gives us better performance.

**Introduction to Processes** 
A process:- program in execution.
To execute a program, an OS creates a number of *Virtual Processors* each one for running a different program, and to keep track of these virtual processors the OS keeps a "**Process Table**", containing *registry values, memory maps, open files* etc... jointly called a "**Process Context**".
- different from the hardware's "**Processor Context**", w/c handles hardware interrupts. (stored in CPU registers & Includes *program counter, stack pointer, addressing registers*. Used to restore execution after an interrupt)

An OS has to ensure that independent processes cannot maliciously affect the correctness of each other's behavior. (It makes the fact that multiple processes may be sharing the CPU and other resources transparent.)
- Concurrency transparency comes at a price, creating separate address spaces for each process, switching between processes (context switch). 
- During a context switch, Apart from saving the data as currently stored in various registers (including the program counter and stack pointer), the operating system will also have to modify registers of the Memory Management Unit (MMU) and invalidate address translation caches, such as in the Translation Lookaside Buffer (TLB).
- And if there are more processes than it can hold in memory at a time, it might swap to disk.

**Introduction to Threads** 
Like a process, a thread executes its own piece of code, independently of other threads. However, threads don't attempt to achieve a high degree of concurrency transparency, w/c results in less performance overhead of context switching.
- a **Thread context** often contains only *processor context*(HW context) and some other info for thread management like, if it is blocked on a mutex so it won't be selected for execution.
- Information that is not strictly necessary to manage multiple threads is generally ignored. For this reason, protecting data against inappropriate access by threads within a single process is left entirely to application developers. 
- *Processor* context is contained in a thread context, and that, in turn, a *thread* context is contained in a *Process* context. (nested)
- Because threads are not automatically protected against each other the way processes are, development of multithreaded applications requires additional intellectual effort.

**Thread usage in non-distributed systems** 
In a single-threaded process, a **blocking** call blocks the whole program.
- Multi-threading solves this because we can have multiple threads doing different parts of the process, like one for user interaction and another for updating the UI, etc..
- Multi-threading also allows **parallelism**, each thread is assigned to a different CPU or core, while shared data are stored in shared main memory.
	- When properly designed, such parallelism can be transparent: the process will run equally well on a uniprocessor system, albeit slower.

- Multithreading is also useful in the context of large applications. Such applications are often developed as a collection of cooperating programs, each to be executed by a separate process.
	- In Unix, this is implemented through the IPC, but the drawback of all IPC mechanisms is that communication often requires relatively extensive context switching.
	- the two processes have separate address spaces, so the kernel must mediate. 
		- **S1 (user → kernel):** Process A traps into the kernel (system call); MMU switches to kernel-mode memory permissions and TLB is flushed.
		- **S2 (A → B):** OS saves A's full context, schedules B, loads B's context (registers, page tables, etc.).
		- **S3 (kernel → user):** Process B returns to user mode; MMU switches back to user-mode permissions and TLB is flushed again.

- Instead of using processes, an application can also be constructed such that different parts are executed by separate threads.
	- Communication between those parts is entirely dealt with by using shared data. 
	- Thread context switching can sometimes be done entirely in user space.
- Finally, there is also a pure software engineering reason to use threads: many applications are simply easier to structure as a collection of cooperating threads.

**The cost of a context switch:** 
- Measuring context-switch overhead is hard; clock interrupts are a common proxy (triggered every 0.5–20 ms).
- **Direct overhead** = actual context-switch time (~0.5–1 µs) + handler work (~0.5–7 µs). Relatively small. 
- **Indirect overhead** = cache perturbation from the interrupt; can be ~80% of total overhead.
- The interrupt's handler evicts useful cache blocks (LRU), leaving "holes"; reloading them causes cascading evictions, degrading application performance long after the switch itself.

#### Thread Implementation
- Threads are often provided in the form of a thread package, providing operations to create and destroy threads, as well as operations on synchronization variables like mutexes and condition variables.

Two approaches to implement a thread package:
1. a thread library that is executed entirely in user space. (**User-Level Threads**)
2. have the kernel be aware of threads and schedule them. (**Kernel-level Threads**)

- a user-level thread library has many advantages.,
	- it is cheap to create and destroy threads.
	- switching thread context can often be done in just a few instructions.
		- basically, only the CPU registers need to be stored and reloaded. no need to flush TLB, do CPU accounting and so on.

- A major drawback of user-level threads comes from deploying the many-to-one threading model, multiple threads are mapped to a single schedulable entity. (a blocking system call will block the entire process)
- This problem can mostly be circumvented by using kernel-level threads, which use "one-to-one" threading model in which, every thread is a schedulable entity.
	- the price is that every threaded operation (creation, deletion, synchronization, etc.) have to be carried out by the kernel through a system call.
	- this would make thread context switching as expensive as switching process contexts.

- However, because the performance of context switching is generally dictated by ineffective use of memory caches, and not by the distinction between the many-to-one or one-to-one threading model, many operating systems now offer the latter model, if only for its simplicity.

**Hybrid Threads** 
- Overview: 
	- Each kernel thread can run multiple user threads 
	- User threads managed entirely in user space 
	- Scheduler routine selects the next runnable user thread 
- Thread Table: 
	- Shared among kernel threads
	- Mutexes ensure mutually exclusive access

**Many-to-many threading model:** 
- **Hybrid architecture**: Combines user-level threads and kernel-level threads within a single process. A user-space thread package (handling creation, destruction, mutexes, and condition variables) is shared by multiple kernel threads without kernel intervention.
- **Scheduling & execution**: Each kernel thread has its own stack and runs a user-space scheduling routine over a shared thread table (ready queue), protected by user-space mutexes. User-thread context switches occur entirely in user space, appearing as normal code to the kernel thread.
- **Blocking calls**: When a user thread issues a blocking system call, the OS can switch context to another kernel thread, preventing the entire process from blocking.
- **Advantages**:
	- Low overhead for thread management and synchronization (no kernel calls).
	- Non-blocking process execution during individual thread system calls (given enough kernel threads).
	- Transparent multiprocessing across CPUs/cores, hidden from the application.
- **Examples**: Used in Go and `libfibre`. A variation, **Arachne**, assigns one kernel thread per allocated core (exposing core assignments to the application) and consequently does not support blocking I/O calls.

As a final note, threads are one way to organize concurrent execution, but apps often use concurrent processes instead (e.g., Apache Web server spawns multiple single-threaded processes that communicate via IPC).
Processes have a key advantage: **hardware-enforced data-space isolation**, out-of-bounds access triggers a hardware exception handled by the OS. Threads share memory, so the developer must manually manage concurrent access, with no hardware protection.

#### Threads in distributed systems
An important property of threads is that they can provide a convenient means of allowing blocking system calls without blocking the entire process. This property makes threads particularly attractive to use in distributed systems, as it makes it much easier to express communication in the form of maintaining multiple logical connections at the same time.

**Multithreaded Clients**
*Parallel Connections* 
To hide WAN latency, distributed systems initiate communication and proceed with other work. Multithreaded Web browsers illustrate this: after fetching the HTML, separate threads fetch images/assets over blocking connections in parallel, displaying content progressively so users aren't stuck waiting for the whole page.

*Replicated Servers* 
Threads allow simultaneous connections to different replicas. Entire web document can be displayed faster compared to a non-multithreaded client.

**Note 3.3 (Exploiting client-side threads for performance):** 
- **Thread-level parallelism (TLP)**: Measures how effectively an application utilizes multicore processors (excluding idle time):
  $$TLP = \frac{\sum_{i=1}^{N} i \cdot c_i}{1 - c_0}$$
	where $c_i$ is the fraction of time exactly $i$ threads execute simultaneously, $c_0$ is the idle fraction, and $N$ is the maximum number of concurrent threads.
- **Browser findings (Blake et al., 2010)**: Typical web browsers had a TLP between 1.5 and 2.5 (effectively using only 2 to 3 cores), even though they create hundreds of threads with tens active at once (most are blocked on I/O).

**Multithreaded servers** 
Although there are important benefits to multithreaded clients, the main use of multithreading in distributed systems is found at the server side. 
- multithreading simplifies server code considerably, improving maintainability
- and makes it much easier to develop servers that exploit parallelism to attain high performance, even on uniprocessor systems.

*Advantages of threads in Servers* 
- Enables sequential programming with blocking system calls 
- Multiple threads can run in parallel, improving throughput

**Dispatcher/Worker Model in Multithreaded Servers** 
Server Operation Steps 
- Dispatcher thread continuously reads incoming client requests 
- Each request is assigned to an idle worker thread 
- Worker threads perform blocking operations (e.g., reading from disk) 
- If a worker thread is blocked, another thread is scheduled immediately 
- Maximizes CPU utilization and increases the number of requests handled per time unit

A server can be: e.g.
1. A **multithreaded server** - Parallelism, blocking system calls
2. **single-threaded server** - No parallelism, blocking system calls, OR 
3. to run the server as a big single-threaded **finite-state machine**. - Parallelism, nonblocking system calls
	- e.g. instead of blocking on disk access request, it schedules an asynchronous (non-blocking) disk operation for which it will later be **interrupted** by the OS.
	- this doesn't follow the "sequential process" the 2 others do.

Threads make it possible to retain the idea of sequential processes that make blocking system calls and still achieve parallelism.
- Blocking system calls make programming easier as they appear as just normal procedure call.

-  We can also use processes instead of threads to organize a server, which has the benefit of protection against accidental access to shared data by the OS. However, if there is a lot of IPC, we may see a performance degradation compared to threads.

## Virtualization
What is Virtualization? Technology allowing multiple virtual machines (VMs) to share one hardware system.
- Purpose: resource sharing, improved utilization, and application flexibility.
- Hardware (CPU, memory, I/O) and software (OS, libraries) can be virtualized. 
- Separates hardware from software for better efficiency.

Threads and processes can be seen as a way to do more things at the same time. Even in single core computers they give us the illusion of of simultaneity/ parallelism.

Virtualization is basically doing the pretending for CPUs that threads do but for other resources as well.

**Virtualization in DS** 
One of the most important reasons for introducing virtualization, back in the 1970s, was to allow legacy software to run on expensive mainframe hardware. The software included the operating system it was developed for.
- this stopped becoming an issue as hardware became more powerful and the number of OS flavors decreased.
- But in late 1990s, 1st the HW and low level systems software changes reasonably fast but the higher level apps (middleware and apps) were more stable, it brought a situation where legacy software can not be maintained in the same pace as the platform it relies on.
	- Virtualization can help here by porting the legacy interfaces to the new platforms.

- Additionally, networking changed how system admins maintain large and heterogenous servers, each running different apps. At the same time the various resources should be easily accessible to these apps. 
- Virtualization can help by letting each application run on its own virtual machine, possibly including the related libraries and operating system, which, in turn, run on a common platform.

**Types of Interfaces** 
- Instruction Set Architecture (ISA) – hardware- software 
- System call interface – operating system 
- Library/API interface – hides system calls

#### Levels of Virtualization (where the boundary sits)
These are the **interfaces** at which virtualization can happen, from lowest to highest. They describe *what* is being virtualized, not how.

1. **ISA Level**: interface between hardware and software, the instruction **set** architecture (machine instructions). Emulates one ISA on top of another.
	- Two sub**sets**:
		1. *Privileged instructions* - executable only by the OS (kernel mode).
		2. *Non-privileged (General) instructions* - executable by any program (user mode).
	- Implemented via:
		- Code interpretation (slow)
		- Dynamic binary translation (faster)
	- e.g. `Bochs`, `Crusoe`, QEMU, BIRD, Dynamo

2. **Hardware Level**: the physical hardware itself, below the ISA. (hypervisor)
	- Provides VMs with virtual CPUs, memory, and I/O.
	- Early example: IBM VM/370 (1960s). Modern example: Xen hypervisor for x86 servers.
	- Also called HAL (Hardware Abstraction Layer) level; examples: VMware, Virtual PC, User-mode Linux

3. **Operating System Level**: system calls offered by an OS.
	- Creates isolated containers on a single server, that behave like independent servers.
	- e.g. Docker, Solaris zones, Jail, Virtual Environment, FVM

4. **Library Support Level**: library calls forming an API, hiding system calls.
	- Instead of virtualizing hardware (level 1) or the whole OS (level 2), you virtualize only the application runtime/API. 
	- Virtualization intercepts API calls through API hooks.
	- Examples: WINE (Windows apps on UNIX), `vCUDA` (GPU acceleration inside VMs).

5. **Application Level**: the end-user applications themselves, running on top of the library/API layer.
	- Examples: Java Virtual Machine (JVM), Microsoft .NET CLR.

> [!note] 
> The book only lists the 3, ISA, OS and Library levels, the 5 here is from the teacher's slides.
> Though one can assume the remaining two (HW and App) are included in ISA and Library respectively.

#### Types of Virtualization (how it is implemented)
These are the **architectural approaches**, independent of the level above. They describe *how* virtualization is built.

**Two approaches to virtualization:** ![[Pasted image 20261109120144.png]]
1. **Process VM**: a runtime provides an abstract instruction set for a *single process* (e.g., JVM interpreting bytecode, or Wine emulating Windows on Unix). Must also mimic system calls.
2. **Native VMM**: a layer directly on top of hardware offering the full ISA, allowing multiple guest OSes to run concurrently and independently on one platform. Handles device drivers itself. e.g. KVM(Kernel-based Virtual Machine), VMware (ESXi).
3. **Hosted VMM**: a variant of the native approach that runs *on top of a host OS* instead of bare metal, reusing the host OS's facilities (drivers, etc.) while getting special privileges. Popular in data centers/clouds. e.g. VirtualBox.

> [!note]
>**Why VMs matter** (Rosenblum & Garfinkel): They improve reliability/security by isolating entire applications/environments (a failure or attack no longer takes down the whole machine) and improve portability by decoupling software from hardware, making full environments movable between machines.

####  VMM (Virtual Machine Monitor)
A Hardware-level virtualization adds a layer between real hardware and OS. (Native VMM)
It manages hardware resources of the system and interprets program access to the hardware.
- It enables multiple OS instances to run on the same hardware.

**A VMM must provide:** 
1. An *Identical environment* to the original source.
2. A minor performance decrease.
3. Complete control of all system resources.

**Performance matters** 
- Pure emulators are too slow for real use, but 
- Efficient VMMs execute the majority of instructions directly on hardware.
- Only exceptional cases require VMM intervention.

**Responsibilities of a VMM** 
1. Allocate HW resources to programs/VMs efficiently.
2. Prevent unauthorized access to resources not assigned to a VM.
3. Reclaim and redistribute resources when VMs terminate or underutilize them.
4. Monitor resource usage to ensure fair sharing among VMs.
5. Support performance isolation and security between VMs.

#### OS-Level Virtualization
WHY OS- level?
- HW-level VMs are slow to initialize and store.
	- Slow performance
	- Low density
	- Need for para-virtualization (a technique where the guest OS is modified to know it's running in a VM, so it could makes direct `hypercalls` to the original hypervisor, instead of being emulated)

- OS-level virtualization provides faster, more resource-efficient solution.
- Each VE has: Processes, file system, user accounts Network interfaces, IPs, routing tables, firewall rules
- All VEs share the same OS kernel -> called single-OS image virtualization.

**Advantages of OS-Level** 
- Minimal startup/shutdown costs
- High scalability
- Hosts and VMs can be synchronized when needed.
- Faster initialization of VMs for cloud environments.

**Limitations** 
- All VEs must belong to the same OS family(d/t distros of the same OS), but not d/t OSs. 
- Resource duplication can incur significant overhead if not managed carefully.
- Often considered a secondary choice compared to HW-assisted virtualization.

##### Containers/ Virtual Execution Environments (VEs)
Are the modern, mainstream implementation of OS-level virtualization.

**Virtual machines** offer a means to run applications relying on a specific operating environment, including its instruction set and operating system, to run independently across different platforms. 
However, often we see that applications are relatively stable when it comes to the used instruction set and operating system, yet do rely on specific libraries and other support software.
- In these cases, what we really want is to allow different applications to run side-by-side, each using its own environment of support software. This is what **containers** do.

A **container** can be thought of a collection of binaries (also called images) that jointly constitute the software environment for running applications.
They run as a process on the host OS (e.g., Linux) rather than as a full OS.

Each container sees itself as an independent machine: 
- Own IP address, 
- Isolated filesystem,
- Isolated process tree.

A **container** virtualizes the software environment for an application, giving it its own view of directories, libraries, and dependencies (like a `chroot` subdirectory acting as root in Linux).
- chroot ("change root") is a Unix/Linux system call/command that changes the root directory (/) of a process to a different directory.
- A naive `chroot`-style copy isn't enough: processes across containers need **isolation**, copying full environments is **inefficient** (shared libs duplicated), and the host OS needs **resource control** over its own resources.
- Linux solves these with three mechanisms:
	1. **Namespaces** - give each container's processes their own view of identifiers (PID, network, mount points, etc.), isolated from other containers.
	2. **Union file system** - layers file systems so containers share read-only base layers but get their own writable top layer (efficient).
	3. **`cgroups`**(**Control groups**) - enforce resource limits (CPU, memory, I/O) on process groups.

In the end, a container can be thought of an archive of files that are placed somewhere in a filesystem, together with a specific stack of common, shared, existing read-only subdirectories.

**Problems Containers Solve** 
Containers bundle an application with parts of its OS environment(dependencies, libraries, and runtime).
- *Configuration Management*: we test apps in the same environment they run in production.
- *Infrastructure Management*: we run multiple containers on a single machine.

##### Docker
A popular tool for building, managing and running containers.
- **Docker Hub** - provides standardized images.

Docker supports massive deployment with minimal effort.
Real world examples: AWS ECS, Kubernetes, Azure Container Instances.

**Docker Registry Concepts** 
- *Registry*: Stores container images online (e.g., Docker Hub, `JFrog`, AWS, Azure). 
- *Repository*: Named location in a registry for a type of image. 
- *Tag*: Identifies a specific version of an image (e.g., `ubuntu:jammy`).

- Fully qualified image name: `registry/repository:tag` 

**Key commands** 
```
docker image ls -> list images
docker container ls -a  -> list all containers
docker run --rm IMAGE  -> auto-delete an image after run
docker system prune -> delete non-running containers.
docker container stop CONTAINERI D  -> Stop container
```

Container = image + writable filesystem layer.
Each container runs as an isolated VM.
Containers provide strong isolation for resources, ensuring that each application runs independently. With its own CPU, memory, disk, and network allocation.

#### virtual machines Vs. containers
**Performance** 
- Obvious ones criteria includes CPU and memory usage, likewise, various I/O measurements.

*Linux containers (LXC) against Linux virtual machines (KVM) by `Sharma`* 
- baseline shows containers favored against containers, but the difference is not big, except for I/O, here VMs perform significantly less than containers.
	- mainly because in traditional I/O the OS plays a crucial role, it has to execute many privileged instructions (w/c can only run in kernel mode. w/c VMs have to translate to the real HW).
- to what extent the performancee of one application influences that of another?
	- this aspect boils down to the question how well scheduling resources among competitors actually is.
	- in general containerization has more difficulty isolating independent applications and scheduling for CPU usage as well as for disk performance is handled better through VMs.

#### Applications of VMs in DS
The most important application of VMs in DS lies in Cloud Computing. three types of services
- **Infrastructure-as-a-Service (IaaS)** covering the basic infrastructure 
- **Platform-as-a-Service (PaaS)** covering system-level services 
- **Software-as-a-Service (SaaS)** containing actual applications

Virtualization plays a key role in IaaS. Instead of renting out a physical machine, a cloud provider will rent out a virtual machine (monitor) that usually shares the HW with others.

 **Example: Amazon Elastic Compute Cloud, or simply EC2's Underlying VM/cloud concepts (ignoring Amazon specifics):** 
- **AMI = boot disk image**: A pre-built, installable package (OS kernel + services) that you launch to create a running VM, equivalent to booting from a disk.
- **Instance = the running VM**: Created by launching an image; you configure its resources (CPU, memory, storage, network, platform).
- **Location transparency**: You don't know/control which physical machine runs your VM, only roughly which region.
- **Networking**: Each VM gets a private IP (internal comms) and a public IP (external access), mapped via NAT.
- **Transient vs. persistent storage**: Local disk attached to a VM is lost when it stops; persistent data requires attaching external/virtual block storage (mountable like a hard disk, survives restarts, re-attachable to other VMs).
- **IaaS value proposition**: Lets you build entire distributed systems of networked VMs with configurable resources, accessible over the internet, without owning/maintaining physical hardware.

## Code Migration
Traditionally, distributed systems mainly focused on passing data. 
In some cases, passing programs (even while executing) simplifies system design.

**Reasons for Migrating Code** 
- ***Performance***: Move processes from heavily loaded to lightly loaded machines. 
	- Offload client tasks to servers to reduce network traffic.
	- Run form-processing logic on clients to minimize server load.
	- Mobile agents: small programs that move across sites to perform tasks in parallel.
- ***Resource Optimization***: Migrate VMs to minimize active nodes in data centers. 
- ***Data Proximity***: Execute code close to data sources (e.g., databases, mobile devices).

# CH 4: Communication
Low-level layers recap 
- Physical layer: contains the specification and implementation of bits, and their transmission between sender and receiver 
- Data link layer: prescribes the transmission of a series of bits into a frame to allow for error and flow control
- Network layer: describes how packets in a network of computers are to be routed.

For many distributed systems, the lowest-level interface is that of the network layer.

The transport layer provides the actual communication facilities for most distributed systems.
- TCP: connection-oriented, reliable, stream-oriented communication 
- UDP: unreliable (best-effort) datagram communication

**Middleware** 
Is invented to provide common services and protocols that can be used by many applications.
- A rich set of communication protocols 
- (Un)marshaling of data, necessary for integrated systems
- Naming protocols, to allow easy sharing of resources
- Security protocols for secure communication 
- Scaling mechanisms, such as for replication and caching

**Types of communication**

**1. Transient versus Persistent Communication**
- **Transient communication**: The communication server discards a message when it cannot be delivered to the next server or to the receiver. The message exists only while both sender and receiver are executing.
- **Persistent communication**: A message is stored at a communication server for as long as it takes to deliver it. The sender and receiver do not need to be active at the same time.

**2. Asynchronous versus Synchronous Communication**
- **Asynchronous communication**: The sender continues executing immediately after submitting a message for transmission (non-blocking).
- **Synchronous communication**: The sender is blocked until its request is known to be accepted.
- **Places for synchronization** (where the sender can block):
	1. **At request submission**: The sender blocks until the message is placed into the local communication buffer or sent to the network.
	2. **At request delivery**: The sender blocks until the message is delivered to the intended receiver.
	3. **After request processing**: The sender blocks until the receiver has processed the request and returned a reply.


### Client/Server
Client/Server computing is generally based on a model of transient synchronous communication: 
- Client and server have to be active at the time of communication
- Client issues request and blocks until it receives reply
- Server essentially waits only for incoming requests, and subsequently processes them

**Messaging** 
Message-oriented middleware 
Aims at high-level persistent asynchronous communication: 
- Processes send each other messages, which are queued 
- Sender need not wait for immediate reply, but can do other things
- Middleware often ensures fault tolerance

#### Remote Procedure Call (RPC)
Communication between caller & callee can be hidden by using procedure-call mechanism.

Operation
1. Client procedure calls client stub. 
2. Stub builds message; calls local OS. 
3. OS sends message to remote OS. 
4. Remote OS gives message to stub. 
5. Stub unpacks parameters; calls server. 
6. Server does local call; returns result to stub. 
7. Stub builds message; calls OS.
8. OS sends message to client’s OS.
9. Client’s OS gives message to stub. 
10. Client stub unpacks result; returns to client.

Client and server need to properly interpret messages, transforming them into
machine-dependent representations.

Some assumptions
- Copy in/copy out semantics: while procedure is executed, nothing can be assumed about parameter values.
- All data that is to be operated on is passed by parameters. Excludes passing references to (global) data.

#### Message - oriented communication
**Sockets** 

| Operation | Description                                                                            |
| :-------- | :------------------------------------------------------------------------------------- |
| `socket`  | Create a new communication end point                                                   |
| `bind`    | Attach a local address to a socket                                                     |
| `listen`  | Tell operating system what the maximum number of pending connection requests should be |
| `accept`  | Block caller until a connection request arrives                                        |
| `connect` | Actively attempt to establish a connection                                             |
| `send`    | Send some data over the connection                                                     |
| `receive` | Receive some data over the connection                                                  |
| `close`   | Release the connection                                                                 |

**ZeroMQ** 
Provides a higher level of expression by pairing sockets: one for sending messages at process P and a corresponding one at process Q for receiving messages. All communication is asynchronous.
Three patterns
- Request-reply
- Publish-subscribe
- Pipeline

**Message-oriented middleware** 
Asynchronous persistent communication through support of middleware-level queues. Queues correspond to buffers at communication servers.

| Operation | Description |
| :-------- | :------------------------------------------------------------------------------------- |
| PUT | Append a message to a specified queue |
| GET | Block until the specified queue is nonempty, and remove the first message |
| POLL | Check a specified queue for messages, and remove the first. Never block |
| NOTIFY | Install a handler to be called when a message is put into the specified queue |

**Message broker** 
Message queuing systems assume a common messaging protocol. That all apps agree on a message format.
Broker handles app heterogeneity in an MQ system:
- Transforms incoming messages to target format
- Often acts as an app gateway
- May provide subject-based routing capabilities (i.e. Pub-sub capabilities)
e.g. AQMP(advanced message -queuing Protocol)

**Application level multicasting** 
- Organizes nodes of a distributed system into an overlay network and use that network to disseminate data.
	- Often a tree, leading to unique paths
	- Alternatively, a mesh network, requiring a form of routing

*Basic approach to building a multicast distribution tree* 
1. Initiator generates a multicast identified `mid`.
2. Lookup `succ(mid)`, the node responsible for `mid`.
3. Request is routed to `succ(mid)`, which will become the root.
4. If `P` wants to join, it sends a `join` request to the root.
5. When request arrives at `Q`:
	- `Q` has not seen a join request before(not on the tree yet) -> it becomes a forwarder; `P` becomes a child of `Q`, join requests continue to be forwarded. (Q joins the tree purely to relay messages)
	- `Q` knows about the tree ->`P` becomes child of `Q`, no need to forward join request any more.

Metrics:
![[Pasted image 20261230151113.png]]
- Link Stress - how often does an ALM message cross the same physical link? Example: message from A to D needs to cross ⟨Ra, Rb⟩ twice(see the ALM cost calculation below).
- **Stretch** measures how much **longer (slower)** it is to send a message through the **overlay (ALM) path** compared to sending it directly over the **underlying physical network** (the shortest path through the routers).
$$\text{Stretch} = \frac{\text{Delay of ALM-level path}}{\text{Delay of network-level path}}$$
An ideal stretch is $1$ (meaning the overlay adds zero extra delay).

Example (from $B$ to $C$)
1. **Network-level path (direct shortest path through routers):**
   If $B$ sends directly to $C$ over the Internet, the shortest route is:
   $$B \to R_b \to R_d \to R_c \to C$$
   $\text{Delay} = 1 + 40 + 5 + 1 = 47$ 
2. **ALM-level path (following the thick black overlay lines):** In the overlay tree, $B$ is not directly connected to $C$. The message must follow the overlay hops $B \to E \to D \to C$, where each overlay hop still has to travel over the physical routers underneath:
	- **$B \to E$:** $B \to R_b \to R_a \to R_e \to E = 1 + 7 + 30 + 1 = 39$
	- **$E \to D$:** $E \to R_e \to R_c \to R_d \to D = 1 + 20 + 5 + 1 = 27$
	- **$D \to C$:** $D \to R_d \to R_c \to C = 1 + 5 + 1 = 7$ $$\text{Total ALM delay} = 39 + 27 + 7 = 73$$
3. **Result:** 
   $\text{Stretch} = \frac{73}{47} \approx 1.55$ 
   This means sending from $B$ to $C$ via the ALM overlay takes about $1.55\times$ as long as sending it directly over the physical network.

**Flooding** 
- `P` simply sends a message `m` to each of its neighbors and each neighbor will then will forward that message, except to `P` & only if it had not seen `m` before.
- A variation: Let `Q` forward a message with a certain probability `pflood` , possibly even dependent on its own number of neighbors (i.e., node degree) or the degree of its neighbors.

**Epidemic Protocols** 
Assume there are no write - write conflicts:
- Update operations are performed by a single server.
- A replica passes updated state to only a few neighbors.
- Update propagation is lazy, i.e. not immediate
- Eventually, each update should reach every replica

*Two forms of epidemics* 
- **Anti-entropy** - each replica regularly chooses another replica at random and exchanges state differences, leading to identical states afterwards.
	- Principle operations: A node P selects another node Q from the system at random.
		- **Pull** - P only pulls in new updates from Q
		- **Push** - P only pushes its own updates to Q
		- **Push-Pull** - P and Q send updates to each other. (takes O(log N)) rounds to disseminate updates to all N nodes. 
- **Rumor spreading** - a replica which has just been updated (`S`) (i.e., has been contaminated), tells several other replicas about its update (contaminating them as well)
	 - If a server is contacted to which the update has already propagated, `S` stops contacting other servers with probability $p_{stop}$.

**A lot of equations here for anti entropy and rumor that I don't think will come up in tests so I am skipping them, page 43-46** 

**Deleting Values** 
Problem - we cannot remove an old value from a server and expect the removal to propagate instead, mere removal will be undone in due time using epidemic algorithms.

Solution - Removal has to be registered as a special update by inserting a *data certificate*.
- When to remove the death certificate? 2 Methods:
	1. Run a global algorithm to detect weather the removal is known everywhere and then collect the certificates.
	2. Assume death certificates propagate in finite time, and associated a maximum lifetime for a certificate (risks it not reaching all servers)

# CH 5 - Coordination
### Physical Clocks
Problem: sometimes we need the exact time not just an ordering.
Solution: universal coordinated time (UTC)
- Based on the number of transitions per second of the cesium 133 atom.

**Precision($\pi$)** - the deviation between two clocks on any two machines.
$$\forall t, \forall p, q : |C_p(t) - C_q(t)| \leq \pi$$
with $C_p(t)$ - the computed clock time of machine $p$ at UTC time $t$.

**Accuracy** In the case of accuracy, we aim to keep the clock bound to a value $\alpha$:
$$\forall t, \forall p : |C_p(t) - t| \leq \alpha$$

**Synchronization**:
- *Internal synchronization*: keep clocks precise 
- *External synchronization*: keep clocks accurate

**Clock Drift** 
- A clock comes specified with its maximum clock drift rate $\rho$. - Clock specification.
- $F(t)$ denotes oscillator frequency of the hardware clock time $t$.
- $F$ is the clocks ideal (constant) frequency - up to spec.
	- $\forall t:(1-\rho)\leq \frac{F(t)}{F}\leq(1+\rho)$ 

By using hardware interrupts we couple a software clock to the hardware clock, and thus also its clock drift rate:
- $\forall:1-\rho \leq \frac{dC_p(t)}{dt}\leq1+\rho$ 

**Detecting and adjusting incorrect times (NTP):**
- **Getting time from a timeserver ($S$):** Client ($C$) sends a request at $T_1$; $S$ receives it at $T_2$, replies at $T_3$, and $C$ receives the reply at $T_4$.
- **Assumption (symmetric delay):** Request and response take roughly the same time: $\delta T_{req} = T_2 - T_1 \approx T_4 - T_3 = \delta T_{res}$.
- **Relative clock offset ($\theta$):** How much $C$ needs to adjust its clock to match $S$:
$$\theta = T_3 + \frac{(T_2 - T_1) + (T_4 - T_3)}{2} - T_4 = \frac{(T_2 - T_1) + (T_3 - T_4)}{2}$$
- **Estimated one-way delay ($\delta$):** Half the round-trip time excluding server processing:
$$\delta = \frac{(T_4 - T_1) - (T_3 - T_2)}{2}$$
- **NTP selection:** Collect multiple $(\theta, \delta)$ pairs and pick the $\theta$ with the **minimal** delay $\delta$ (lowest network congestion/asymmetry gives the most accurate offset).

Skipped: Reference broadcast synchronization

**The Happened-before relationship** 
Issue: usually what really matters is that processes agree on the order in which events occur.
- If a and b are two events of the same process and a comes before b, then $a \rightarrow b$ 
- If a is the sending of the message and b is the receipt, then $a \rightarrow b$ 
- If $a \rightarrow b$ and $b \rightarrow c$, then $a \rightarrow c$ 

This introduces a partial ordering of events in a system with concurrent processes.

### Logical clocks
Problem: how do we maintain a global view of the system's behavior that is consistent with the happened- before relation?
Solution: attach a timestamp $C(e)$ to each event $e$, satisfying the following properties:
- P1 - if $a$ and $b$ are two events in the same process and $a \rightarrow b$, then we demand that $C(a)\lt C(b)$.
- P2 - If $a$ corresponds to sending a message $m$, and $b$ is the receipt of that message, then also $C(a) \lt C(b)$.

##### Lamport(scalar) clocks
(type of logical clocks)
How to attach a timestamp to an event when there’s no global clock? -> maintain a consistent set of logical clocks, one per process. 

Each process $P_i$ maintains a local counter $C_i$ and adjusts it as follows:
1. For each new event that takes place within $P_i$, $C_i$ is incremented by $1$.
2. Each time a message $m$ is sent by process $P_i$, the message receives a timestamp $ts(m) = C_i$.
3. Whenever a message $m$ is received by a process $P_j$, $P_j$ adjusts its local counter $C_j$ to $\max\{C_j, ts(m)\}$, and then executes step 1 (increments $C_j$ by $1$) before passing $m$ to the application.

- Property P1 is satisfied by (1); Property P2 by (2) and (3). 
- It can still occur that two events happen at the same time. We can avoid this by breaking ties through process IDs.

Consider three processes with event counters operating at different rates, (larger overrides smaller ones)
![[Pasted image 20261230165353.png|425]]

Logical clocks can be implemented in a middleware between the network and application layer.

**Example: Totally Ordered Multicast**
- **Problem:** All replicas must apply concurrent updates in the **exact same order**, otherwise they diverge.
	- e.g., Initial balance = $\$1000$. $P_1$ adds $\$100$, $P_2$ adds $1\%$.
	- Order $(P_1, P_2) \to (1000 + 100) \times 1.01 = \$1111$.
	- Order $(P_2, P_1) \to (1000 \times 1.01) + 100 = \$1110$.
- **Solution (using Lamport clocks):** *(Assumes reliable, FIFO communication, with ties broken by process IDs)* 
  1. **Send & Sort:** When $P_i$ sends a timestamped message $m_i$ to all processes (including itself), each receiver places $m_i$ into its local queue, **sorted by timestamp**.
  2. **Acknowledge:** Upon receiving $m_i$, a process broadcasts an acknowledgment (ACK) to everyone else.
  3. **Deliver when safe:** A process $P_j$ only delivers $m_i$ to the application when:
     - $m_i$ is at the **head** (lowest timestamp) of its queue, **AND** 
     - It has received a message (or ACK) with a **larger timestamp** from **every other process** $P_k$.
- **Why this works:** Because communication is FIFO, once $P_j$ sees a newer timestamp from every process, it knows no older message (with timestamp $< ts(m_i)$) can still arrive later. Everyone therefore delivers messages in the exact same timestamp order.

##### Vector Clocks
(type of logical clocks)
Lamport’s clocks do not guarantee that if $C(a) \lt C(b)$ that a *causally preceded* b.
We say that $b$ may causally depend on $a$ if $ts(a) < ts(b)$, meaning: $k$ - index
- $\forall k: ts(a)[k] \leq ts(b)[k]$, and
- $\exists k': ts(a)[k'] < ts(b)[k']$.

Precedence vs. dependency 
- We say that a causally precedes b. 
- b **may** causally depend on a, as there may be information from a that is propagated into b.

**Solution:** Each process $P_i$ maintains a vector $VC_i$:
- $VC_i[i]$ is the local logical clock at process $P_i$.
- If $VC_i[j] = k$, then $P_i$ knows that $k$ events have occurred at $P_j$.

**Maintaining vector clocks:**
1. Before executing an event, $P_i$ executes $VC_i[i] \leftarrow VC_i[i] + 1$.
2. When process $P_i$ sends a message $m$ to $P_j$, it sets $m$'s (vector) timestamp $ts(m) = VC_i$ after executing step 1.
3. Upon receiving message $m$, process $P_j$ sets $VC_j[k] \leftarrow \max\{VC_j[k], ts(m)[k]\}$ for each $k$, executes step 1 ($VC_j[j] \leftarrow VC_j[j] + 1$), and then delivers the message to the application.

Example:
![[Pasted image 20261230173237.png|558]]

Explanation(AI):
This example shows how process $P_3$ uses **vector timestamps** to tell whether two messages it receives ($m_2$ from $P_1$, and $m_4$ from $P_2$) are **causally related** or **concurrent (potentially conflicting)**.

All three processes start at $(0, 0, 0)$.
- Situation (a): $m_2$ happens before $m_4$ (Causal order)
	1. $P_2$ sends $m_1$ to $P_1$ $\to ts(m_1) = (0, 1, 0)$.
	2. $P_1$ receives $m_1$ $\to (1, 1, 0)$, then sends $m_2$ to $P_3$ $\to ts(m_2) = (2, 1, 0)$.
	3. $P_1$ does a local event $\to (3, 1, 0)$, then sends $m_3$ to $P_2$ $\to ts(m_3) = (4, 1, 0)$.
	4. $P_2$ receives $m_3$ $\to (4, 2, 0)$, then sends $m_4$ to $P_3$ $\to ts(m_4) = (4, 3, 0)$.

**Comparison at $P_3$:**
- $ts(m_2) = (2, 1, 0)$
- $ts(m_4) = (4, 3, 0)$

Every element in $ts(m_2)$ is $\leq$ the corresponding element in $ts(m_4)$ ($2 \leq 4$, $1 \leq 3$, $0 \leq 0$), and at least one is strictly smaller.
- Therefore, **$ts(m_2) < ts(m_4)$**.
- **Conclusion:** $m_2$ **may causally precede** $m_4$ (in fact, $P_1$ sent $m_2$ before sending $m_3$, which reached $P_2$ before $P_2$ sent $m_4$). $P_3$ knows $m_2$ came first.

- Situation (b): $m_2$ and $m_4$ are concurrent (Potential conflict)
	1. $P_2$ sends $m_1$ to $P_1$ $\to (0, 1, 0)$; $P_1$ receives it $\to (1, 1, 0)$.
	2. $P_1$ sends $m_3$ to $P_2$ first $\to ts(m_3) = (2, 1, 0)$.
	3. $P_2$ receives $m_3$ $\to (2, 2, 0)$, then sends $m_4$ to $P_3$ $\to ts(m_4) = (2, 3, 0)$.
	4. Meanwhile, $P_1$ does a local event $\to (3, 1, 0)$, then sends $m_2$ to $P_3$ $\to ts(m_2) = (4, 1, 0)$.

**Comparison at $P_3$:**
- $ts(m_2) = (4, 1, 0)$
- $ts(m_4) = (2, 3, 0)$

Compare element-by-element:
- Position 1: $4 > 2$
- Position 2: $1 < 3$

Neither vector is $\leq$ the other in all positions, so **neither $ts(m_2) < ts(m_4)$ nor $ts(m_2) > ts(m_4)$** holds.
- **Conclusion:** $m_2$ and $m_4$ are **concurrent** (neither caused the other), so they **may conflict** (for example, if both are trying to update the same record independently).

##### Causally ordered multicasting
We can now ensure that a message is delivered only if all causally preceding messages have already been delivered.

**Adjustment:**
- $P_i$ increments $VC_i[i]$ **only** when sending a message, and $P_j$ only "adjusts" $VC_j$ when receiving a message (i.e., it does not increment $VC_j[j]$).

**Delivery condition:** $P_j$ postpones delivery of $m$ (sent by $P_i$) until:
1. $ts(m)[i] = VC_j[i] + 1$
2. $ts(m)[k] \leq VC_j[k]$ for all $k \neq i$

Example 1:
![[Pasted image 20261230174316.png|351]]

Example 2: Take $VC_3 = [0, 2, 2]$, $ts(m) = [1, 3, 0]$ from $P_1$. What information does $P_3$ have, and what will it do when receiving $m$ (from $P_1$)?
1. What information $P_3$ has ($VC_3 = [0, 2, 2]$)
	- $VC_3[1] = 0$: $P_3$ has delivered **$0$ messages** from $P_1$.
	- $VC_3[2] = 2$: $P_3$ has delivered **$2$ messages** from $P_2$.
	- $VC_3[3] = 2$: $P_3$ itself has sent **$2$ messages**.

2. Checking the delivery conditions for $m$ ($ts(m) = [1, 3, 0]$ from $P_1$)
	- $P_3$ checks the two conditions for delivering a message from $P_1$ ($i = 1, j = 3$):
	1. **$ts(m)[1] = VC_3[1] + 1$?**
		 - $1 = 0 + 1$ $\to$ **Yes** (this is the next expected message from $P_1$).
	2. **$ts(m)[k] \leq VC_3[k]$ for all $k \neq 1$?**
	   - For $k = 2$: $ts(m)[2] \leq VC_3[2] \implies 3 \leq 2$ $\to$ **No!**
	   - For $k = 3$: $ts(m)[3] \leq VC_3[3] \implies 0 \leq 2$ $\to$ Yes.

3. What $P_3$ will do
	- $P_3$ will **postpone (buffer) the delivery of $m$** to its application.
	- **Why:** $ts(m)[2] = 3$ tells $P_3$ that $P_1$ had already delivered a **3rd message from $P_2$** before sending $m$, whereas $P_3$ has only delivered $2$ messages from $P_2$ ($VC_3[2] = 2$). $P_3$ will wait until that missing 3rd message from $P_2$ arrives and is delivered (bringing $VC_3[2]$ to $3$), and only then deliver $m$.

### Mutual exclusion
**Problem:** Several processes in a distributed system want exclusive access to some resource.

**Basic solutions:**
- **Permission-based:** A process wanting to enter its critical region, or access a resource, needs permission from other processes.
	- A *centralized* solution could be using a coordinator node that gives out permissions.
- **Token-based:** A token is passed between processes. The one who has the token may proceed in its critical region, or pass it on when not interested.
	- One way you implement this is Token ring algorithm, a token is passed in the logical ring.

##### Ricart & Agrawala (Distributed Mutual Exclusion)
A permission-based algorithm using Lamport timestamps (with process IDs to break ties) and reliable, totally ordered broadcast, without separate `ACK` messages:

1. **Requesting entry:** When process $P_i$ wants to enter the critical region, it builds a request containing `(resource, process_id, timestamp)` and sends it to all $N - 1$ other processes, then waits until it receives `OK` from **every** process.
2. **Receiving a request:** When process $P_j$ receives a request from $P_i$, it checks its own state:
	- **Not interested** (neither in the critical region nor waiting for it): immediately send `OK` to $P_i$
	- **Already in the critical region:** do **not** reply; defer (queue) $P_i$'s request.
	- **Also waiting to enter:** compare timestamps. If $P_i$'s request has an **earlier** timestamp (or equal timestamp with lower process ID), send `OK` to $P_i$; otherwise defer $P_i$'s request.
3. **Exiting:** When $P_j$ leaves the critical region, it sends `OK` to all processes whose requests it deferred, and clears its queue.

- **Cost & Trade-off:** Requires $2(N - 1)$ messages per entry ($N - 1$ requests + $N - 1$ `OK`s). Eliminates the single coordinator from permission based, but is still vulnerable to crashes: if **any** single process crashes and stops replying, all other processes block forever.

##### Decentralized mutual exclusion
**Principle:**
- Assume every resource is replicated $N$ times, with each replica having its own coordinator $\implies$ access requires a majority vote from $m > N/2$ coordinators. A coordinator always responds immediately to a request.

**Assumption:**
- When a coordinator crashes, it will recover quickly, but will have forgotten about permissions it had granted.

**How robust is this system?**
- Let $p = \Delta t / T$ be the probability that a coordinator resets during a time interval $\Delta t$, while having a lifetime of $T$.
- The probability $P[k]$ that $k$ out of $m$ coordinators reset during the same interval is:
$$P[k] = \binom{m}{k} p^k (1 - p)^{m - k}$$
- If $f$ coordinators reset $\implies$ correctness is violated when there is only a minority of nonfaulty coordinators: when $N - (m - f) \geq m$, or $f \geq 2m - N$.
- The probability of a violation is:
$$\sum_{k=2m-N}^{m} P[k]$$

**Implications & Conclusions:**
- **Bare majority ($m = N/2 + 1$) is not safe enough:** Even with large $N$ ($16$ or $32$), if $m$ is only $N/2 + 1$, just $2$ coordinator resets ($f \geq 2m - N = 2$) violate correctness, giving high violation probabilities (e.g., up to $\sim 10^{-2}$ at $30\text{ sec/hour}$).
- **Raise $m$ well above $N/2$ for robustness:** Increasing $m$ (e.g., to $\frac{3}{4}N$, like $12/16$ or $24/32$) drops the violation probability dramatically ($< 10^{-21}$ to $< 10^{-43}$), at the cost of lower availability (harder to gather $m$ votes, leading to more retries $k$).

##### Mutual Exclusion: Algorithm Comparison
| Algorithm     | Messages per entry/exit                    | Delay before entry (message times) | Key Trade-off                                                                       |
| ------------- | ------------------------------------------ | ---------------------------------- | ----------------------------------------------------------------------------------- |
| Centralized   | $3$                                        | $2$                                | Fastest and fewest messages, but single point of failure                            |
| Distributed   | $2(N - 1)$                                 | $2(N - 1)$                         | No single coordinator, but high message cost and sensitive to node crashes          |
| Token ring    | $1, \dots, \infty$                         | $0, \dots, N - 1$                  | Low entry delay, but wastes bandwidth passing an idle token forever                 |
| Decentralized | $2kN + (k - 1)N/2 + N$ ($k = 1, 2, \dots$) | $2kN + (k - 1)N/2$                 | Fault-tolerant (no single point of failure), but expensive when retries ($k$) occur |

##### Example: Simple Locking with ZooKeeper
- **Basics:** Centralized coordination server with **nonblocking** client-server communication (clients get immediate responses). Maintains a tree-based namespace (like a filesystem) where clients can create, delete, update, check existence, and subscribe to node change notifications.
- **Locking protocol:**
	- **Lock:** $C_1$ creates node `/lock`. If $C_2$ tries to acquire it and is told `/lock` already exists, $C_2$ subscribes to notifications on `/lock` and waits.
	- **Unlock:** $C_1$ deletes `/lock`, and all subscribed clients are notified.
- **Race condition:** If $C_1$ deletes `/lock` *after* $C_2$ is told it exists, but *before* $C_2$ subscribes to notifications, $C_2$ misses the deletion and blocks forever.
- **Solution (Versioning):** Attach version numbers to nodes so updates/watches only succeed if the version has not changed:
	- $R(n) \to R(n, k)a$: read value $a$ of node $n$ along with its current version $k$.
	- $W(n, k)a$: write $a$ to node $n$ **only if** its current version is still $k$.

### Election algorithm
An algorithm requires that some process acts as a coordinator. The question is how to select this special process dynamically.
In many systems, the coordinator is chosen manually (e.g., file servers). This leads to centralized solutions $\implies$ single point of failure.

**Teasers** 
1. If a coordinator is chosen dynamically, to what extent can we speak about a centralized or distributed solution?
2. Is a fully distributed solution, i.e. one without a coordinator, always more robust than any centralized/coordinated solution?

**Basic assumptions** 
- All processes have unique id’s
- All processes know id’s of all processes in the system (but not if they are up or down)
- Election means identifying the process with the highest id that is up

##### Election by Bullying
Consider $N$ processes $\{P_0, \dots, P_{N-1}\}$ where $\text{id}(P_k) = k$. When a process $P_k$ notices that the coordinator is no longer responding to requests, it initiates an election:
1. $P_k$ sends an `ELECTION` message to all processes with higher identifiers: $P_{k+1}, P_{k+2}, \dots, P_{N-1}$.
2. If no one responds, $P_k$ wins the election and becomes coordinator.
3. If one of the higher-ups answers, it takes over the election and $P_k$'s job is done. (The higher up continues the election process)

##### Election in a ring
Process priority is obtained by organizing processes into a (logical) ring. The process with the highest priority should be elected as coordinator.
- Any process can start an election by sending an election message to its successor. If a successor is down, the message is passed on to the next successor.
- If a message is passed on, the sender adds itself to the list. When it gets back to the initiator, everyone had a chance to make its presence known. 
- The initiator sends a coordinator message around the ring containing a list of all living processes. The one with the highest priority is elected as coordinator.

##### Elections by proof of work
- Consider a potentially large group of processes, Each process is required to solve a computational puzzle.
- When a process solves the puzzle, it broadcasts its victory to the group.
- We assume there is a conflict resolution procedure when more than one process claims victory.

Solving a computational puzzle - makes use of a secure hashing function `H(m)`.
- Finding a function $H^{-1}$ such that $m=H^{-1}$ is computationally extremely difficult. (Trial and error)
- Assume a globally known secure hash function $H^*$. Let $H_i$ be the hash function used by $P_i$.
	- **Task:** Given a bit string $h = H_i(m)$, find a bit string $\tilde{h}$ such that: $$h^* = H^*\big(H_i(\tilde{h} \odot h)\big)$$	where:
		- $h^*$ is a bit string with $K$ leading zeroes.
		- $\tilde{h} \odot h$ denotes some predetermined bitwise operation on $\tilde{h}$ and $h$.

By controlling $K$, we control the difficulty of finding $\tilde{h}$ . If $p$ is the probability that a random guess for $\tilde{h}$ will suffice: $p = (1/2)^K$.

e.g., in many $PoW$-based blockchain systems, $K=64$. About 10 minutes on a super computer to find $\tilde{h}$.

##### Election by proof of stake
We assume a blockchain system in which $N$ secure tokens are used:
- Each token has a unique owner
- Each token has a uniquely associated index, $1\le K\le N$.

Principle:
- Draw a random number $k \in \{1, \dots, N\}$ 
- Look up the process $P$ that owns the token with index $k$, $P$ is the next leader.

The more tokens a process owns, the higher probability it will be selected as a leader.

### Gossip-based coordination

**Aggregation** 
Typical applications:
- **Data dissemination**: the most important
- **Aggregation**: let every node $P_i$ maintain a variable $v_i$. When two nodes gossip, they each reset their variable to $v_i,v_j  \leftarrow (v_i+V_j)/2$, result: in the end each node will have the computed average $\bar v = \sum_i v_i/N$.

**Peer sampling** 
For many gossip-based applications, you need to select a peer uniformly at random from the entire network. In principle, this means you need to know all other peers. Impossible?
- Each node maintains a list of $c$ references to other nodes.
- Regularly, pick another node at random and exchanges roughly $c/2$ references.
- When the application needs to select a node at random, it also picks a random one from its local list.

Observation: selection of peer from the local list becomes indistinguishable from selecting uniformly at random peer from the entire network.

**Gossip-based overlay construction** 
*Essence*: maintain two local lists of neighbors, the lowest is used for providing a peer -sampling service. The highest list is used to carefully select application-dependent neighbors.

**Secure gossiping** 
*Dramatic attack* - consider when exchanging references, a set of colluding nodes systematically returns links only to each other -> hub attack.
- On a network with 100,000 nodes, a local list size c = 30, and only 30 attackers. After less than 300 rounds, the attackers have full control.

Solution: gathering statistics
This is what measuring indegree distributions tells us: which fraction of nodes (y-axis) have how many other nodes pointing to them (x-axis)?

*Basic approach*: When a benign node initiates an exchange, it may either use the result for gathering statistics, or for updating its local list. An attacker is in limbo: will its response be used for statistical purposes or for functional purposes? 
*Observation*: When gathering statistics may reveal colluders, a colluding node will be forced to behave according to the protocol.

### Distributed event matching
A process specifies in which events it is interested (subscription `S`).
When a process publishes a notification `N` we need to see whether `S` matches `N`.
- The hard part is implementing the match function in a scalable manner.

**General approach** 
What is needed:
- `sub2node(S)`: map a subscription `S` to a nonempty subset of **S** of servers.
- `not2node(N)`: map a notification `N` to a nonempty subset of **N** of servers make sure that $S\cap N\not = \emptyset$ .

*Observation*:
- Centralized solution is simple $S=N=\{s\}$, i.e. a single server.
- Topic-based publish-subscribe - also simple: each S and N is tagged with a single topic; each topic is handled by a single server(rendezvous node). 
- Content-based publish-subscribe - to: a subscription takes the form (attribute, value) pair, e.g. `range: 1<x<10`, `containment:` $x \in \{red, blue\}$ , prefix: `url.startswith("https")`

**Gossiping: Sub-2-Sub** 
- **Goal:** To realize scalability, make sure that subscribers with the same interests form just a single group.
- **Model:** There are $N$ attributes $a_1, \dots, a_N$. An attribute value is always (mappable to) a floating-point number.
- **Subscription:** Takes forms such as $S = \langle a_1 \to 3.0, a_4 \to [0.0, 0.5) \rangle$:
	- $a_1$ should be $3.0$;
	- $a_4$ should lie in $[0.0, 0.5)$;
	- other attribute values don't matter.

A subscription $S_i$ specifies a subset in an N-dimensional space. We are interested only in notifications that fall into $S = \bigcup_i S_i$.

**Secure publish-subscribe** 
The dilemma:
- *Referential coupling*: messages should be able to flow from a publisher to subscriber while guaranteeing anonymity. -> We can not set up a secure channel.
- Also, not knowing where the message comes from imposes integrity problems.
- A trusted broker may not always be possible, especially when dealing with sensitive info.

Solution:
- Allow for searching and matching on encrypted data, without the need for decryption.
- PEKS: accompany encrypted messages with a collection of (encrypted) keywords and search for matches on keywords.

**Public-Key Encryption with Keyword Search (PEKS)** 
- Using a public key $PK$, a message $m$ and its $n$ keywords $KW_1, \dots, KW_n$ are stored at a server as the encrypted message $m^*$:  $$m^* = [PK(m) \mid PEKS(PK, KW_1) \mid PEKS(PK, KW_2) \mid \dots \mid PEKS(PK, KW_n)]$$
- A subscriber gets the accompanying secret key.
- For each keyword $KW_i$, a trapdoor $T_{KW_i}$ is generated: $T_W(m^*)$ returns `true` iff $W \in \{KW_1, \dots, KW_n\}$.

$T_{KW_i}$ and $T_W$ are the **same thing**, just using $W$ as a general placeholder for any keyword:
- $T_{KW_i}$ is the trapdoor for a specific keyword $KW_i$.
- $T_W$ is the trapdoor for whatever keyword $W$ the subscriber is searching for.


$KW^∗_i = PEKS(PK, KW_i )$ 
**$KW^*_i$** is the **encrypted version of keyword $KW_i$** produced by the PEKS function using the public key $PK$:
- $KW_i$: the plaintext keyword (e.g., `"network"`).
- $PEKS(PK, KW_i)$: encrypting that keyword with the public key $PK$.
- $KW^*_i$: the resulting encrypted keyword stored inside $m^*$, which the server can test against a subscriber's trapdoor $T_W$ without learning what $KW_i$ is.

### Location Systems
A node $P$ needs $d + 1$ landmarks to compute its own position in a $d$-dimensional space. 
Consider two-dimensional case.
P needs to solve three equations in two unknowns ($x_P,y_P$):
$$d_i=\sqrt {(x_i-x_p)^2+(y_i-y_p)^2}$$

##### Global Positioning System (GPS)
- **Assumption:** Satellite clocks are accurate and synchronized.
	- It takes time before a signal reaches the receiver.
	- The receiver's clock is out of sync with the satellites.
- **Basics:**
	- $\Delta_r$: unknown deviation of the receiver's clock.
	- $x_r, y_r, z_r$: unknown coordinates of the receiver.
	- $T_i$: timestamp on a message from satellite $i$.
	- $\Delta_i = (T_{now} - T_i) + \Delta_r$: measured delay of the message sent by satellite $i$.
	- Measured distance to satellite $i$: $c \times \Delta_i$ ($c$ is the speed of light).
	- Real distance:	$$d_i = c\Delta_i - c\Delta_r = \sqrt{(x_i - x_r)^2 + (y_i - y_r)^2 + (z_i - z_r)^2}$$
- **Observation:** To find your position in 3D space, you normally have **3 unknowns** ($x_r, y_r, z_r$). However, your GPS receiver's clock is not synchronized with the satellites' atomic clocks, so there is a **4th unknown**: the receiver's clock error $\Delta_r$.

- Each satellite $i$ gives you **1 equation**: $c\Delta_i - c\Delta_r = \sqrt{(x_i - x_r)^2 + (y_i - y_r)^2 + (z_i - z_r)^2}$ 
	- where $(x_i, y_i, z_i)$ and $\Delta_i$ are known.

- Because you have **4 unknowns** ($x_r, y_r, z_r, \Delta_r$), you need **4 equations** to solve for all of them, which means you must receive signals from at least **4 satellites** at the same time.

***I've lost interest in the upcoming 2 topics: AI summarized.*** 
##### WiFi-Based Location Services (When GPS is not an option)
- **Basic idea:** Keep a database of known access points (APs) with their coordinates and estimate the distance to each. With $3$ detected APs, a device can compute its position.
- **War driving (locating APs):** Move around with a WiFi + GPS device recording $N$ GPS locations $\{\vec{x}_1, \dots, \vec{x}_N\}$ where an AP is detected, then estimate the AP's position as the centroid:  $$\vec{x}_{AP} = \frac{\sum_{i=1}^{N} \vec{x}_i}{N}$$
- **Problems:** Limited GPS accuracy at each sample $\vec{x}_i$, nonuniform AP transmission range, and too few sampled points $N$.

##### Logical Positioning of Nodes (Latency-Based)
- **Problem:** Measured network latencies to landmarks fluctuate, so computed distances are inconsistent (they may not even fit in geometric space).
- **Solution (minimize errors):** 
  1. $N$ landmark nodes $L_1, \dots, L_N$ measure their pairwise latencies $\tilde{d}(L_i, L_j)$.
  2. A central node assigns each landmark coordinates in an $m$-dimensional space ($N > m$) by minimizing the error between the measured latencies $\tilde{d}(L_i, L_j)$ and the resulting geometric distances $\hat{d}(L_i, L_j)$.
  3. Any node $P$ measures its latency to the $N$ landmarks and computes its own coordinates by minimizing its distance errors to them.
- **Observation:** In practice, a small dimension $m$ (around $6$ or $7$) is enough to estimate latencies within a factor of $2$ of the actual value.


# CH 6: 






















# CH - we don;t care

---
## Clients
**Networked User Interfaces** 
Two ways client machines provide the means for users to interact with remote servers:
1. For each remote service, the client will have a separate counterpart that contact the service over the network.
	- e.g. a  calendar running on a smartphone needing to synchronize with a remote, possibly shared calendar.
2. To provide direct access to remote services by offering only a convenient user interface. (thin client)
	- effectively the client is a terminal with no need for storage, leading to an app-neutral solution

**Virtual desktop environment** 
As cloud computing further matured, it became opportune to actually turn the cloud into a virtual desktop environment for end users. The only thing needed was the client-side software to access that desktop environment. e.g. Google's chrome OS.

**Client-side software for distribution transparency** 
- **Client software** is more than just UI, it includes local processing, communication, and components for distribution transparency.
- **Access transparency** is handled by a **client stub**, generated from the server's interface definition. The stub exposes the same interface as the server but hides architecture differences and the actual communication: it turns local calls into messages to the server and converts replies back into return values (RPC-style).
- **Location/migration/relocation transparency** relies on a good **naming system** and often client-side cooperation (e.g., client notified of server relocation, middleware transparently rebinds).
- **Replication transparency** can be client-side: requests are forwarded to all replicas, and the client software collects responses and returns a single result to the application.
- Servers are often *less* transparent than clients, for performance and correctness reasons.
- **Failure transparency** is typically handled by **client middleware**: it can retry connections to a server, fail over to another server after repeated failures, or return **cached data** from a previous session (e.g., Web browsers showing cached pages when a server is unreachable).
- **Concurrency transparency** is handled mainly by **intermediate servers** (e.g., transaction monitors) and requires little client-side support.

## Servers
#### General design issues
A server is a process implementing a specific service on behalf of a collection of clients. 
n essence, each server is organized in the same way: it waits for an incoming request from a client and subsequently ensures that the request is taken care of, after which it waits for the next incoming request.

**Concurrent versus iterative servers** 
- *Iterative server* - the server itself handles the request and if necessary, returns a response to the requesting client.
- *Concurrent server* - passes the requests to a separate thread or another process, after which it waits for the next incoming request. e.g. a multithreaded server
	- an alternative implementation for CS is to fork a new process for each new incoming request. (used in many UNIX systems), 
	- The thread or process that handles the request is responsible for returning a response to the requesting client.

**Contacting a server: end points** (summary)
- Clients contact servers through **end points (ports)**; each server listens on a specific port.
- **Well-known services** use globally assigned ports (e.g., FTP = 21, HTTP = 80, assigned by IANA), the client only needs to find the machine's network address (via name services).
- **Dynamic services** get ports assigned by the OS at runtime; clients must first **look up** the port via a **daemon** on the server's machine that tracks each service's current port (the daemon itself listens on a well-known port).
- To avoid resource waste from many idle server processes, a **superserver** (e.g., Unix `inetd`) can listen on multiple ports and **fork a process per request**, which exits when done.

**Interrupting a server** 
- Problem: a client may need to cancel an in-progress server operation (e.g., abort a large file upload).
- Naive approach: client exits abruptly, breaking the connection; server eventually tears it down assuming a crash.
- Better approach: send **out-of-band data** processed before other client data:
	- Option A: separate **control endpoint** for urgent data, with normal data on a lower-priority endpoint.
	- Option B: send urgent data over the **same connection** (e.g., TCP urgent data), interrupting the server (e.g., via a signal in Unix) to inspect and handle it.

**Stateless vs. stateful servers** 
- **Stateless**: keeps no client state (or only soft state with expiry); easy recovery after crash; Web server example. State can be simulated (open/read/close per request) or offloaded to client (cookies). Soft state = server maintains state only for a limited time, then discards it (client must poll after expiry).
- **Stateful**: keeps persistent client state (e.g., file lock tables); better performance but complex crash recovery (must restore full state). Session state is temporary per user; permanent state lives in databases.  

