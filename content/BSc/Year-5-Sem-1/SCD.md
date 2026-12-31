---
title: Software Component Design
teacher: Gizate D.
---
# CH 1: Intro and Basic Concepts

**SWE** is a branch associated with the development of software product using well-defined scientific principles, methods and procedures.
Software engineering helps to reduce programming complexity by using two important techniques:  abstraction and decomposition
- **Abstraction** is simplifying the problem by omitting irrelevant details.
- **Decomposition** is dividing the problem into small & manageable sub problems.

Types of software
- *Purpose*: System or Application Software
- *Platform*: Native or Cross-Platform
- *Deployment*: Installed or Cloud-based
- *License*: Proprietary or Open-source
- *Size*: Small-scale or Enterprise
- *User* Interface: GUI or CLI

**Design** is a process to transform user requirements into some suitable form, which helps the programmer in software coding and implementation.
- transforming user requirements(problem domain) -> implementation(solution domain)

What to design?
- Data / Database design
- UI / Front end design
- Architecture design
- Component / Sub-divisions - functional modules with own tasks

**Component based design** 
It focuses on the decomposition of the design into individual functional or logical components that represent well-defined communication interfaces containing *methods*, *events*, and *properties*.
It provides a higher level of abstraction and divides the problem into sub-problems, each associated with component partitions.

**Why?** 
- To reduce the software crisis such as complexity, difficulty, quality…
- Different standalone components are being engineered to be used for own purpose
- to have reusable components for new projects. -> faster time to market.

**What is component?** 
A software component is a unit of composition with contractually specified interfaces, independently deployable/ deliverable/ configurable and subject to composition by third parties.

From “buy or build” to “buy and build”. - CBSE gives a chance to assemble the system from existing software components(BUY) or/and follow the design pattern to build our own system(BUILD).

**Benefits of CBSE** 
- Reuse of existing solutions than inventing new ones
- allows designers to focus on important issues
- Reduces development time and cost, Reduce time to market
- Easy to replace or maintain

**Characteristics of CBSE** 
- Reusable, - Replaceable
- Encapsulation & Abstraction
- Composable, Independent/ self-contained
- Deployable/configurable/deliverable
- Logically cohesive / High cohesion - Components should contain related and closely related functionalities.
- Loosely coupled  - Components should interact with each other through well-defined interfaces
- Scalable/ extensible
- Maintainable

**Types of CBSE** 
- *Class-Based Components* - often implemented as Classes in OOP and encapsulate data and behavior.
- *Service-Based Components* - provide specific services or functionalities and may be implemented as standalone modules or microservices.
- *Web Components* - designed to be used in web applications and are encapsulated HTML, CSS, and JavaScript.

**Processes in CBSE** 
Req. Analysis -> Component Identification -> Specification -> Design Composition -> Data Design -> Algorithm Design

- *Requirements Analysis*: Functional and non-functional requirements for the system as a whole, defining what the overall software must accomplish.
- *Component Identification*: Identify the specific functionality or feature that the component will provide within the overall system. Consider reusability.
- *Specification*: Define the component's interface, including methods, parameters, and data structures. - its purpose.
- *Design Decomposition*: Break down the component into smaller, manageable sub-components or modules, if necessary.
- *Data Design*: define data structures and data flows, including how data is processed and stored.
- *Algorithm Design*: Specify the algorithms and logic that the component will use to perform its functions.

#### Where CBSE is used? Application:
1. **Enterprise Application**: use modular components for HR, payroll, and customer management systems.
2. **Web Applications**: Modern web applications rely on reusable front-end and back-end components.
3. **Cloud-Based Systems**: Cloud services often use microservices, which are individual components that can scale independently.
4. **Embedded Systems**: Devices such as smart appliances use modular components to manage specific tasks like sensor monitoring or user input.


**Processes Involved During Component Design** 
1. *Requirement Analysis*: Identify the specific functionality the component needs to perform.
2. *Specification*: Define the component's interface, expected inputs, outputs, and how it will interact with other components.
3. *Design and Implementation*: Build the component while following the defined specifications.
4. *Testing*: Components are individually tested for functionality and performance before being integrated into the larger system.
5. *Integration*: Combine components with the larger system and ensure seamless interaction.

# CH 2: Software Component Specification And Repositories
Software components can be:
- Off the Shelf components - ready-made, purchased from vendors, minimal to no customization.
- Third-party components - developed by external companies, used to add specialized features.
- Full-experience components - Existing component from another app, used as-is.
- Partial-experience components - Existing component that needs customization before use.
- New components - built from scratch for unique project needs.

**Software Component Specification** 
- is a blueprint for a particular software component.
- outlines things necessary to understand, build and integrate a component.
- depicts the specific set of hardware and software components that make up the system.
- it should focus on what the software is to do (functionality) rather than how (implementation mechanisms).
- Can range from high-level overviews to intricate/complicated low-level details, depending on the project's scope and the development phase.

**What does a Software components Specification contain?** 
- **Functionalities**: the actions the component performs.
- **Interfaces**: How other components or systems interact with it.
- **Dependencies**: external systems, libraries or components
- **Interactions**: Communication rules
- **Responsibilities**: the scope of the tasks the component handles.

#### Provides and requires interfaces
A component specification describes the component only through its interfaces. `Sommerville`
distinguishes two kinds:
1. **Provides Interface**: services the component offers to other components.
2. **Requires Interface**: services the component needs from other components.

`Szyperski`: a component is “a unit of composition with contractually specified interfaces and explicit context dependencies only” – the requires interface makes those dependencies explicit.

**A specification is a contract: four levels of contractual detail** 
1. *Syntactic* - Interface definitions – operation names, parameters and types – so components can be assembled.
2. *Behavioral* - Pre-conditions and post-conditions (and invariant) that state what each operation requires and guarantees.
3. *Synchronization* - (when/how to call it) Rules for the order and concurrency of calls – how operations may be coordinated.  Prevents race conditions and invalid call sequences.
4. *Quality of Service* - Measurable properties such as response time, availability and quality of results. Non-functional guarantees

### Software Component Repository
A repository, or repo, is a centralized digital storage that developers use to make and manage changes to an application’s source code.
- has features that allow developers to easily track code changes, simultaneously edit files, and efficiently collaborate on the same project from any location.
- Anyone of the stakeholders can pull from the repo for new features or bug fixes.

**Why use a Repository?** 
- It allows software development teams to implement multiple changes to a software’s program code without compromising the main source code. - (branches, Merge conflicts)
- To introduce new features or bug fixes without affecting the production version of the application.

**Types Of Repositories** 
- Local Repository - Hosted within an org. secure and private.
- Public Repository - open to all, promotes sharing and open-source collaboration.
- Hybrid Repository - combines both to achieve selective sharing. e.g. enterprise GitHub setups.

*Package registries: repositories of reusable components* 
- `npm` registry
- `maven` central
- `pip`, `PyPI`
- `NuGet` Gallery
- `Docker Hub`

*Advantages of Repositories* 
- Contribution
- Documentation - using repo tools to develop robust documentation
- Portfolio - acts as a portfolio for developers
- Integration with Other Tools
- Track Changes for Multiple Versions and Blame

*Popular example Repositories* 
- **GitHub** - based on git, enables team collaboration and review workflows.
	- Has GitHub actions for CI/CD automation
	- Integrates with tools like VS code, slack and docker
	- Ideal for OSS, academic and professional projects

- **Bitbucket** - by `Attlasian`. fully integrates with `Jira`.
	- supports git
	- Provides Bitbucket Pipelines for CI/CD automation.
	- has branch-level permissions.
	- pull requests and peer code reviews.
	- best for enterprise and Agile development teams.

#### Constructs of Repository
1. **Version Control System (VCS)**: a software that helps manage changes to files over time.
	 - Tracks modification, maintains a historical record of changes and enables collaboration among multiple contributors.
2. **Local Repository** -  resides on a developer's machine.
3. **Remote Repository** - central storage location where the project is shared among multiple developers. e.g. GitHub, GitLab, ...
4. **Branch** - a parallel version of the code. allows developers to work on different features or bug fixes independently. they stay independent until merge.
5. **Merge** - the process of combining changes from one branch to another.
6. **Commit** - a commit is a snapshot of changes made to the files in a repository. has a unique identifier and usually accompanied by a message.
7. **Clone** - process of creating a local copy of a remote repository.
8. **Pull** - process of fetching changes from a remote repository and merging into the local.
9. **Push** - sending committed changes from local to remote repository.
10. **Fork** - allows developers to create their own copy, which they can make changes to their fork and propose the changes to the original repository through a pull request.
11. **Tag** - a specific point in the version history marked for reference. often used to label releases or important milestones.
12. **Issues** - a way to track tasks such as enhancements, bugs or other questions.
13. **README** - a document that provides info about a project. How to install, use or contribute.
14. **Collaborators and Teams** - manages who can access and modify the repository.

**Three Generations of Version Control** 
1. **Local VCS** - a simple DB on one developer's machine to keep history of file changes. e.g. RCS (Revision Control System)
2. **Centralized VCS** - one central server holds all versioned files, clients check out files. e.g. CVS(Concurrent Versions System), SVN(Subversion)
3. **Distributed VCS** - every client fully mirrors the repository including complete history, any copy can restore the server. e.g. Git, Mercurial

**A typical GitHub workflow** 
Fork/Clone -> Branch -> Commit -> Push -> Pull request -> Merge -> Tag release

# CH 3: Component Interface, Qualification and Adaptation

### Attributes of Components
- Effective software component design involves defining the structure, behavior, and interactions of each component to ensure the overall system meets its requirements.]

**Key Attributes and Considerations in Component Design** 

- **Modularity**: components should be self contained and can easily be understood, developed, tested and maintained independently.
- **Encapsulation**: hiding the internal details of a component and exposing only the necessary interfaces. Enhances security, reusability and maintainability.
- **Abstraction**: simplifying complex systems by modeling class based on their essential characteristics.
- **Reusability**: allowing them to be easily integrated into different parts of the system or even in other projects.
- **Scalability**: able to handle increased loads or additional features without significant redesign.
- **Flexibility**: enable modifications and adaptations without affecting the entire system.
- **Interoperability**: able to interact seamlessly with other components and external systems. 
- **Maintainability**: component designs should make it easy to locate, fix and update components. Clear documentation, adhering to standards and use of design patterns help here.
- **Low Coupling**: dependencies between components should be minimized, reduced impact of changes on other components.
- **High Cohesion**: implies that elements in within a component are closely related, focusing on a specific set of responsibilities. Enhances it's effectiveness and ease of maintenance.
- **Consistency**: design patterns, naming schemes, and coding styles should be maintained throughout development for better readability and understanding.
- **Performance**: use of optimization techniques and efficient algorithms should be a part of the component design to ensure the system meets performance requirements.
- **Security**: access control, encryption, and secure communication should be included in design.
- **Testability**: designed to facilitate testing, including being able to isolate and test components independently for easier debugging and maintenance.
- **Documentation**: design specs, APIs and usage guides, are essential for future development, maintenance and collaboration among team members.

These attributes allow us to develop robust, maintainable and adaptable components.

### Component Interface
- the boundary or set of methods through which a component interacts with the rest of the system or with other components.
	- defines how other components or modules can use the functionality of a component.
	- serves as a contract that specifies what the component can do and how it can be used.

**Key aspects of a component interface**:
- *Methods and signature*: defines methods that a component that a component exposes.
	- Includes names of methods, parameters, return types and any exceptions it may throw.
- *Access Control*: w/c methods are public and private.
- *Data Structures*: if it deals with complex data structures, a components' interface may define the structure of these data elements and how they can be manipulated.
- *Contracts and Preconditions/Postconditions*: contracts specify the expected behavior of the component's methods.
- *Dependencies*: interfaces often express dependencies on other components or services.
	- dependencies may be in the forms of method parameters, return types or other.
- *Versioning*: in systems where components evolve independently, interfaces may include version information to manage compatibility.
- *Documentation*: crucial for developers who want to use or implement components. it may include details about each method, expected and examples of usage.

In OOP interfaces are a formal way of defining methods in a component.
- an interface in OOP, is a collection of method signatures without implementations.
- classes w/c implement an interface provide concrete implementations for all the methods declared.

Component interfaces play a crucial role in promoting modularity, reusability, and maintainability in software systems.

#### Characteristics of Component Interface
- *Abstraction*: by defining what a component does without specifying how it achieves its functionality.
- *Encapsulation*: hiding internal details of a class or component. clients are only concerned with the methods declared in the interface.
- *Polymorphism*: interfaces facilitate polymorphism by allowing different classes to be treated as instance of the same interface.
- *Method Signatures*: names, parameters. return types and exceptions a class implementing it must adhere to.
- *No Implementations*: typically* interfaces don't contain any implementations. only declare.
- *Multiple Inheritance*: on many programming languages a class is allowed to implement multiple interfaces.
- *Enforcement of Contracts*: interfaces act as contract, a set of rules the implementing classes must follow. good for consistency and reliability.
- *Interoperability*: interfaces enable different components or modules to interact with each other as long as they adhere to the same interface.
- *Versioning*: interfaces can help manage versioning in a system. When an interface is updated all implementing classes may need to be updated, but other components relying on the old interface can remain unaffected until they are ready to adapt. usually helped by Adapters/ wrappers that let a new provider also satisfy the old interface during transition.
- *Documentation*: interfaces serve as a form of documentation, providing clear and concise specifications of methods and functionalities a component offers.
- *Testing*: interfaces simplify testing by allowing for the creation of mock or stub implementations that adhere to the same interface. stubs help us isolate the logic of an interface rather than external dependencies.
- *Ease of Maintenance*: interfaces provide clear separation between the contract and the implementation.

### Selecting criteria of Component
- How to select the right component for a particular purpose? 
	- our choice can significantly impact system's performance, maintainability and overall success.

*Key Criteria to consider when selecting Software Components*:
- **Functionality**: a component should provide the required functionality specified in the requirements.
- **Compatibility**: Ensure that the software component is compatible with the existing system architecture, programming languages and other dependencies.
- **Reliability**: consider its track record, user reviews, and any available reliability metrics.
- **Performance**: speed, efficiency and resource consumption. to meet system requirements.
- **Scalability**: whether the component can scale to accommodate the future growth.
- **Ease of Integration**: to the existing system. well defined interfaces and documentation helps.
- **Maintainability**: ease of maintaining and updating the component. documentation, modular design and proper versioning help.
- **Community Support**: active community around it. Open source benefit from timely updates and bug fixes from diverse group of developers.
- **Licensing**: ensure the license aligns with the project's goals and constraints.
- **Security**: security features, reputation and its track record.
- **Documentation**
- **Cost**: licensing fees, maintenance cost and potential training expenses.
- **Vendor Support**: the level of support and responsiveness the vendor offers.
- **Interoperability**: if components can seamlessly interact with other components and systems in the environment.

### Adaptation Strategies
Modifying components to ensure their effectiveness, compatibility and performance within a given system.
- Adaptations can be necessary when components need to interact with different environment, handling varying data formats and meet changing requirements.

*Common Adaptation Strategies* 
- **Interface Adapters**: to bridge the gap between different interfaces and communication protocols. Can involve creating wrappers or adapters to translate method calls or messages.
- **Data Format Conversion**: to transform data between formats ensuring compatibility with other components with varying data representations.
- **Middleware Integration**: to facilitate communication and integration between components. Middleware can abstract the underlying complexities of inter-component communications.
- **Aspect-Oriented Programming**: used to modularize cross-cutting concerns, such as logging, security, or error handling. This allows for the dynamic adaptation of these concerns without directly modifying the core component logic.
- **Caching and Performance Optimizations**: caching can be adapted to changing access patterns and reduce load on external services.
- **Proxy or Wrapper Components**: to add an additional layer of control or functionality around existing components.
- **Adaptive Algorithm**: designing algorithms to be adaptive to adjust their behavior based on changing input conditions or system states.
- **Cross-Cutting Concern Modules**: identify and modularize cross-cutting concerns, such as logging, authentication, or error handling, into separate modules that can be dynamically adapted or replaced.



# CH 4: Component Model, Composition and Integration

### Component Model
It is a standard that defines how components are built, described and deployed/integrated.
- How interfaces must be defined and which elements - operations names, parameters, exceptions - must appear in the interface definition.
- Components that use the same model can work together easily because they 'speak the same language.

**Example component models** 
- *Enterprise JavaBeans (EJB)* - java enterprise components
- *COM+ / .NET model* - Microsoft platform components
- *COBRA Component model (CCM)* - language independent distributed components

| Model | Platform / vendor | Interface definition | Deployment unit | Typical use |
|---|---|---|---|---|
| Enterprise JavaBeans (EJB) | Jakarta EE servers (WildFly, Payara, WebLogic) | Java interfaces and annotations | JAR / EAR file | Enterprise business systems |
| COM+ / .NET | Microsoft Windows, .NET runtime | COM IDL; .NET assemblies and metadata | DLL / assembly | Windows and enterprise applications |
| CORBA Component Model (CCM) | OMG standard; ORB products | CORBA IDL (language-independent) | Component package | Distributed, multi-language systems |
| Modern equivalents | Spring, OSGi, Web Components, containers | Java/TypeScript interfaces, OpenAPI | Bundle, image | Modular apps and microservices |
#### Elements of a component model
Every component model defines 3 groups of elements.
1. Interfaces - how a component is described (e.g. An interface definition language) and what it must include.
	- Interface definitions, specific interfaces, composition rules

2. Usage information - how a component is found and used. (Unique global name/handle)
	- Naming conventions, metadata access(lets other components discover its interface and attributes at runtime), customization

3. Deployment and use - how a component is packaged (as independent, executable entries with their configurations and documentation) and run
	- Packaging, documentation, evolution support

e.g. An EJB is described by a java interface, found through a JNDI name, and deployed as a JAR file into an application server.
e.g. A payment component exposes authorize() and refund(), is registered as ‘`payments/v2`’, and is shipped as a container image with its configuration file.

**EXAMPLE: Defining a component interface** 
The same component interface written for two component models
```java title:'COBRA IDL'
module Banking {
  exception InsufficientFunds { double balance; };
  interface Account {
    double getBalance();
    void deposit(in double amount);
    void withdraw(in double amount)
         raises (InsufficientFunds);
  };
};
```

```JAVA title:'Java interface (EJB style)'
@Remote
public interface Account {
  double getBalance();
  void deposit(double amount);
  void withdraw(double amount)
       throws InsufficientFundsException;
}
```

#### Middleware support: component model services
A model is implemented by a platform (middleware) that runs the components.
It provides common services, so developers do not rebuild them.

**Platform services** 
- Addressing
- Interface definition
- Exception management
- Component communications

**Support services** 
- Component management
- Transaction management
- Resource management
- Concurrency
- Persistence
- Security

e.g. In EJB, the application server (container) handles transactions and security for a bean, so the developer writes only the business method.

### Latest Component Models
The classic models (COM, CORBA, EJB) introduced the core ideas. Today the same ideas – published interfaces, independent deployment and composition – appear in frameworks, browsers, containers, cloud services and `WebAssembly`.

**The Evolution of Component Models** 

| Period      | Models                                                   | Description                                                            |
| ----------- | -------------------------------------------------------- | ---------------------------------------------------------------------- |
| 1990s       | COM, CORBA                                               | Binary and distributed objects with IDL interfaces                     |
| Early 2000s | EJB, .NET, OSGi                                          | Server containers and modular Java bundles                             |
| 2000s       | Spring, Web services (SOA)                               | Dependency injection; SOAP/WSDL services                               |
| 2010s       | Microservices, Docker, Kubernetes, React                 | Independently deployable services; UI components                       |
| 2020s       | Serverless, micro-frontends, WebAssembly Component Model | Functions, composable front-ends, portable language-neutral components |

#### Front-end component models
**Web Components (browser standard)** 
- Custom elements, Shadow DOM and HTML templates let you create your own HTML tags that work in any framework.

**React, Vue, Angular, Svelte** 
- Each UI component receives data through props (provided interface, (parent's perspective)) and reports user actions through events or callbacks (required interface).

**Design systems** 
- Libraries of shared components (buttons, tables, forms) used across many applications - e.g. Material UI, `shadcn/ui`.

Example: a React component
```js
// Props in, events out
function InvoiceRow({ invoice, onCancel }) {
  return (
    <tr>
      <td>{invoice.number}</td>
      <td>{invoice.total} ETB</td>
      <td>
        <button onClick={() => onCancel(invoice.id)}>
          Cancel
        </button>
      </td>
    </tr>
  );
}
```

#### Microservices and containers as components
Each service is an independently deployable component with its own data and API.

**Microservice = component** 
- *Interface*: a REST, `gRPC` or event API, documented with `OpenAPI` or `AsyncAPI`
- *Usage*: found by a unique service name through service discovery (DNS in Kubernetes)
- *Deployment*: packaged as a container image and deployed independently
- *Own data*: each service owns its database - no shared tables
- *Composition*: through API calls, API gateways and events

#### Component Composition
Composition is the process of putting components together so that they work as one system. Done with a 'glue coded that connects the 'provided' interface of one component with the 'required' interface of another.
It integrates components in a way that preserves their modularity, so each component keeps its own responsibility and can still be replaced.

**Key Ideas** 
- 'Provided Interface' - services a component offers.
- 'Required Interface' - services a component needs from others.
- 'Glue Code' - the code that links components together.
- 'Composite component' - the result of combinations can itself be a component
- 'Goal' - a working system with minimal changes to the parts.

#### Ways to compose components
3 ways:
1. **Sequential** - components run one after another. The "glue code" acts as a pipe passing one's output to another's input. e.g. tax calculation in a valid order
2. **Hierarchical** - one component calls the services of another; the "provided" interface of B matches the "required" interface of A. e.g. "Order" calls "Payment"
3. **Additive** - two or more components are put together to create a new component whose interface combines theirs. e.g. Customer + Address components form a ‘Customer Profile’ component.

##### Composition By Purpose
**Structural composition** - Combining components to form a larger structure - it answers ‘what is the system made of?’.
- Example: a web application combines authentication, user management and data-processing modules to create the overall website structure.

**Behavioral composition** - Defining how components interact at run time to achieve a function - ‘how do they work together?’.
- Example: a video game composes characters, AI systems and user-input handlers to create interactive gameplay.

**Combinatorial composition** - Creating a new, reusable component by combining existing ones.
- Example: combining a map component and a GPS component into a ‘delivery tracker’ component used by several apps.

##### Event-driven and data-driven composition
Two common ways components communicate after they are composed:
1. **Event-driven** composition
	- Components publish and react to events, without calling each other directly. The sender does not know who receives the event, lets components stay loosely coupled.
	- e.g. in a GUI app, components re at to a button click or mouse events to update the UI.

2. **Data-driven** composition
	- Components interact through shared data or a central data source. Each component reads and updates the shared data. This keeps the information consistent across the application.
	- e.g. in an e-commerce app, catalogue, cart and order components read and update product information in one central database.

##### Interface Incompatibility and Adaptors
Components written independently often do not fit together exactly.

- **Parameter incompatibility** - Operations have the same name but different parameter types or numbers.
- **Operation incompatibility** - The names of operations in the provided and required interfaces are different.
- **Operation incompleteness** - The provided interface of one component offers only part of what the other requires.

**Solution**: an adaptor component.
- It sits between two components and converts calls and data from one interface to another, so neither component has to be changed.

##### Challenges of component composition
- **Interoperability** - ensuring different components from different sources, languages, platforms can work together. They may use different data formats, protocols or assumptions.
- **Consistency** - of the composed system. Same data and rules everywhere with no conflicting behavior between components.
- **Configuration** - managing settings, versions, and dependencies of every component in the composed system. Includes managing compatibility of the newer versions.
- **Emergent properties** - performance, security and reliability depend on the whole system not on each part. 
- **Requirement trade-offs** - we may trade some functionality for low costs or faster delivery.
- **Hidden dependencies** - a component may rely on libraries or services that conflict with those of another component, without this being visible in its published interface. e.g. two components relying on different versions of the same library.

### Component Integration
It is the process of combining components into a cohesive and functional system.
It is broader than composition. 
It covers the logical side (interfaces, data formats, protocols) and the physical side (installing components on servers, networks and configuration).
- Integration is complete only when the integrated system has been configured, tested and works as specified.

**Key Ideas** 
- *Logical integration* - matching interfaces, data and protocols
- *Physical integration* - deployment on servers, networks and devices.
- *Configuration* - connection settings, credentials, version
- *Integration testing* - the connected parts work together as a whole?
- *Monitoring* - detecting failures between components in production.

#### Integration Patterns
1. **Direct Integration** - components call each other directly and know each other's details. - Tightly coupled
	- Simple and fast but a change in one component can break another.

2. **Mediated Integration** - an intermediary (broker, bus, API) manages communication between components. 
	- Central control, routing and translations

3. **Loose coupling** - components are independent and communicate only through well defined interfaces, often with messages or events.
	- Easy to change and scale, needs good interface design

| Criterion | Direct integration | Mediated integration | Loose coupling |
|---|---|---|---|
| Coupling | Tight | Medium (through the mediator) | Low |
| Ease of change | Hard - changes ripple to others | Moderate - change the mediator rules | Easy - change behind the interface |
| Performance | Fastest (no intermediary) | Extra hop through the mediator | Depends on network and messaging |
| Failure impact | One failure can stop the chain | Mediator is a single point of failure | Failures are isolated; queues buffer work |
| Typical technology | Method calls, shared libraries | ESB, message broker, API gateway | REST/GraphQL APIs, events, message queues |
| Best for | Small, stable systems | Many legacy systems to connect | Large, evolving, distributed systems |

#### Integration Strategies and Integration Testing
In what order are components integrated and tested?

1. **Big-bang Integration** - all components combined once and tested together. 
	- Quick to start but in case of failure, hard to find the source.
2. **Top-down integration** - starts with top-level components (UI, main control) and add lower components one by one, using stubs for parts not yet ready.
3. **Bottom-up Integration** - start with low-level components (DB access, utilities) and build upwards, using drivers(test harnesses) to call them until higher layers exist.

**Integration Technologies** 
Middleware is a software that sits between components and handles communication, so components do not need to know each other's location or platform.
Asynchronous integration makes systems more resilient to slow or failed components.

*Technologies* 
- REST / `GraphQL` APIs: request–response over HTTP
- `gRPC`: fast service-to-service calls
- Message queues: RabbitMQ, Kafka – asynchronous events
- API gateway: single entry point, security and routing
- Enterprise service bus (ESB): mediated integration of many systems
- Data formats: JSON, XML; contracts with `OpenAPI`

### Modelling Component-Based Systems
Describing the system from different viewpoints with UML.

#### Structural models
What are the parts and how are they related? 
**Class diagrams** 
- Represents the static structure of classes, their attributes, operations and relationships (association, inheritance and composition)
![[Pasted image 20261130122149.png|342]]

**Component diagram** 
High-level components, their provided and required interfaces and their connections.
![[Pasted image 20261130122305.png|359]]

#### Behavioral model
How do the parts behave and interact over time?
**Sequence diagram** 
![[Pasted image 20261130122448.png|276]]

**State diagram** (for Order component)
![[Pasted image 20261130122516.png|339]]

Sequence diagrams show the order of messages between components; state diagrams show the states a component can be in and the events that change them.
- Sequence diagram reveals that Order waits for Payment; the state diagram shows an order cannot be shipped before it is paid.

#### Deployment diagram and data models
Where components run, and what data they store and move.

**Deployment diagram** 
![[Pasted image 20261130122928.png|346]]
Shows the physical nodes (devices, servers) and which components are deployed on each - important for distribution and scalability.
- The deployment diagram shows the order component can be scaled by adding more application servers without moving the database.

**Data models** 
- Entity–Relationship Diagram (ERD): shows data entities (Customer, Order, Product), their attributes and relationships, and how they are stored in a database.
- Data Flow Diagram (DFD): shows how data flows through the system - inputs, processes, data stores and outputs - and which component processes it.

#### Interaction model
How users and components interact to achieve goals?

**Use case diagram** 
Identifies the ways users (actors) interact with the system and the functions it provides.
![[Pasted image 20261130123245.png|276]]

**Communication diagram** 
Shows how components collaborate and the numbered messages they exchange to complete a task.
![[Pasted image 20261130123317.png|282]]
The use case shows what the customer wants to do; the communication diagram shows which components cooperate to make it happen.


# CH 5: Component design for Various Domains and Utilization of Existing component Techniques

### Components in Different Domains
Components can be applied in various domains to design and develop systems with improved efficiency, maintainability, and reusability.

In **SW development** - Developers can design software components that perform specific functions like authentication, database access, or graphical user interface (GUI) rendering.

##### Embedded systems
Designed to perform specific functions within larger systems or products.
Are typically constrained by limited resources such as processing power, memory, and energy. 

Microcontrollers and microprocessors are key components in embedded systems.
ESs often interact with the physical world through sensors and actuators.

Communication Interfaces components: Ethernet controllers, Wi-Fi modules, Bluetooth modules, or serial communication interfaces (e.g., UART, SPI, I2C) are used to enable connectivity and data exchange.

Display and User Interface *components*: LCD displays, touchscreens, buttons, LEDs, and audio interfaces  provide visual or audio feedback and enable user input.

##### **Web Services** and components
Components and web services are two distinct concepts in software development, but they can be complementary in building robust and scalable web applications.

How components and web services are related?
*Component-based development*: designing and building software systems by composing reusable components. 
- Libraries, frameworks, or modules that encapsulate specific functionalities or services.

In the context of web development, components can be UI components (e.g., buttons, forms) or backend components (e.g., authentication, data access). 

Web services are software systems designed to support interoperable interaction over a network, enabling applications to communicate and exchange data.
Characteristics:
- Platform independence - standard protocols like HTTP, XML, SOAP allow different platforms to communicate.
- Interoperability - web protocols and data formats.
- Loose coupling - services are independent and maintain minimal dependencies
- Self-describing - WSDL(web services description language) or `OpenAPI`(for REST)

**Types of Web Services** 
1. SOAP-Based Web Services 
	- Protocol: Uses SOAP (Simple Object Access Protocol). 
	- Features: XML-based; supports strict standards and advanced features like security and transaction handling. 
	- Best for: Enterprise applications requiring robust security and reliability. 
2. RESTful Web Services 
	- Protocol: Relies on REST (Representational State Transfer) principles. 
	- Features: Lightweight, uses HTTP methods (GET, POST, PUT, DELETE); data formats like JSON or XML. 
	- Best for: Scalability, simplicity, and web/mobile applications.

**Components of Web Services** 
1. Service Provider: Publishes and hosts the web service.
2. Service Consumer: Uses the service provided by the provider.
3. Service Registry: Acts as a directory for locating web services (e.g., UDDI).

*Advantages of Web Services* 
1. Cross-Platform Integration
2. Reusability
3. Scalability
4. Standardization
5. Ease of Use

*Disadvantages of Web Services*
1. Performance Overhead: Network latency and protocol parsing can slow down operations.
2. Complex Security: Requires robust encryption, authentication, and authorization mechanisms.
3. Dependency on Network: Service availability relies heavily on network stability.

*How Web Services Work*
1. Service Request: The client (consumer) sends a request using a standard protocol (e.g., HTTP).
2. Processing Request: The provider processes the request and performs the requested operation.
3. Response: The provider returns the response in the requested format (e.g., JSON, XML).

Component and Web Services

| Aspect              | Components                   | Web Services                      |
| :------------------ | :--------------------------- | :-------------------------------- |
| Deployment          | Local                        | Remote                            |
| Communication       | Method calls, inter-process  | HTTP, SOAP, REST                  |
| Coupling            | Tight                        | Loose                             |
| Platform Dependency | Platform-specific            | Platform-agnostic                 |
| Interoperability    | Limited                      | High                              |
| Scalability         | Limited to local system      | Scalable for distributed systems  |
| Use Cases           | Internal application modules | Exposing functionality externally |

##### Microservices
An architectural style that structures an application as a collection of small, autonomous services, each focused on a specific business capability.
Services operate independently but work together to deliver the functionality of a larger system.

**Characteristics** 
1. *Single Responsibility*: Each service handles a specific business function or domain.
2. *Independence*: Services are developed, deployed, and scaled independently.
3. *Decentralized Data Management*: Each service manages its own database.
4. *Technology Agnostic*: Services can use different programming languages, frameworks etc.
5. *Lightweight Communication*: Services communicate over lightweight protocols like HTTP/REST or messaging queues (e.g., RabbitMQ, Kafka).
6. *Failure Isolation*: Failure in one service does not affect the entire application, as other services continue to function.

**Benefits** 
1. *Scalability*: Individual services can be scaled on their own based on demand.
2. *Flexibility in Development*: Teams can use different technologies for different services.
3. *Faster Deployment*: Continuous delivery pipelines and isolated service development.
4. *Fault Tolerance*: Isolation of services ensures system resilience.
5. *Ease of Maintenance*: Smaller codebases are easier to understand, modify, and test.
6. *Enhanced Collaboration*: Teams can focus on specific services, for parallel development.

**Challenges** 
1. *Complexity*: Managing multiple services, especially in communication, deployment, and monitoring.
2. *Data Consistency*: challenges in ensuring transactional consistency.
3. *Latency*: Network calls between services may introduce latency.
4. *Security*: Securing communication and data across multiple services is additional work.
5. *Deployment Overhead*: Requires robust DevOps practices for managing CI/CD pipelines.

**Use Cases** 
1. E-Commerce: Services for user management, product catalog, inventory, and payment.
2. Media Platforms: Separate services for content streaming, user recommendations, and subscription management.
3. Banking and FinTech: services for account management, transaction processing, and fraud detection.
4. Healthcare: modules for patient records, appointment scheduling, and diagnostics.

**Tools and Technologies** 
1. *Containers and Orchestration*: Docker, Kubernetes.
2. *APIs*: RESTful APIs, GraphQL.
3. *Messaging*: Kafka, RabbitMQ, AWS SQS.
4. *Monitoring*: Prometheus, Grafana, Splunk.
5. *Frameworks*: Spring Boot (Java), Flask/FastAPI (Python), Express.js (Node.js).

Web service vs Microservice

| Aspect          | Web Service                               | Microservice                             |
| :-------------- | :---------------------------------------- | :--------------------------------------- |
| Definition      | Communication over the web via protocols. | Small, independent service units.        |
| Scope           | Broader, multi-functional.                | Focused on a single business capability. |
| Coupling        | Tightly coupled.                          | Loosely coupled.                         |
| Deployment      | Single unit.                              | Individually deployable.                 |
| Scalability     | Harder to scale.                          | Easily scalable.                         |
| Technology      | Uniform stack.                            | Diverse stack per service.               |
| Fault Isolation | Failure impacts the whole system.         | Isolated failures.                       |
| Use Case        | Simple, standardized systems.             | Complex, evolving applications           |

