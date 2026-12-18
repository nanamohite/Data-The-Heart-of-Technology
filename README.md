# Data: The Heart of Technology

> A practical pocket guide to the 26 technology domains behind modern data-driven products, with 260 interview questions and concise answer prompts.

**Data lifecycle:** create → capture → process → store → transfer → secure → analyze → use.
Use this guide to revise concepts, connect them to real applications, and explain the trade-offs behind a design.

## Contents

- [How to use this guide](#how-to-use-this-guide)
- [Data lifecycle and reference architecture](#data-lifecycle-and-reference-architecture)
- [The 26 domains: top 10 interview questions each](#the-26-domains-top-10-interview-questions-each)
  1. [Devices and hardware](#1-devices-and-hardware)
  2. [Operating systems](#2-operating-systems)
  3. [Application ecosystem](#3-application-ecosystem)
  4. [Frontend engineering](#4-frontend-engineering)
  5. [Backend engineering](#5-backend-engineering)
  6. [Database and storage](#6-database-and-storage)
  7. [Infrastructure](#7-infrastructure)
  8. [Cloud computing](#8-cloud-computing)
  9. [Artificial intelligence and machine learning](#9-artificial-intelligence-and-machine-learning)
  10. [Quantum computing](#10-quantum-computing)
  11. [DevOps and platform engineering](#11-devops-and-platform-engineering)
  12. [Cybersecurity and privacy](#12-cybersecurity-and-privacy)
  13. [Networking and communication](#13-networking-and-communication)
  14. [Data engineering](#14-data-engineering)
  15. [Analytics and business intelligence](#15-analytics-and-business-intelligence)
  16. [Multimedia and digital content](#16-multimedia-and-digital-content)
  17. [Software testing and quality](#17-software-testing-and-quality)
  18. [Observability and monitoring](#18-observability-and-monitoring)
  19. [Distributed systems](#19-distributed-systems)
  20. [Software architecture](#20-software-architecture)
  21. [Automation and robotics](#21-automation-and-robotics)
  22. [Blockchain and Web3](#22-blockchain-and-web3)
  23. [Digital business and e-commerce](#23-digital-business-and-e-commerce)
  24. [Research and emerging technology](#24-research-and-emerging-technology)
  25. [Healthcare technology](#25-healthcare-technology)
  26. [Banking and finance](#26-banking-and-finance)
- [Product architecture examples](#product-architecture-examples)
- [Small code patterns with big data impact](#small-code-patterns-with-big-data-impact)
- [Quick glossary](#quick-glossary)
- [References and further reading](#references-and-further-reading)

## How to use this guide

Each answer is a concise starting point, not a script to memorize. In an interview, define the concept, describe a real example, then explain one trade-off or failure mode. Question sets are numbered by domain; use the contents links to jump directly to a topic.

## Data lifecycle and reference architecture

Data creates value only when the complete path is reliable: sensors and users create it, applications capture and validate it, services transform and store it, networks move it, security controls protect it, and analytics or products use it.

```mermaid
flowchart LR
    A[People, devices, transactions] --> B[Capture: apps, APIs, sensors]
    B --> C[Validate and enrich]
    C --> D{Process}
    D -->|Events| E[Stream processing]
    D -->|History| F[Batch / ELT]
    E --> G[(Operational stores)]
    F --> H[(Lake / warehouse)]
    G --> I[Product features and APIs]
    H --> J[Analytics and ML]
    I --> K[Customer or business outcome]
    J --> K
    S[Identity, privacy, encryption, governance] -. controls .-> B
    S -. controls .-> D
    S -. controls .-> G
    S -. controls .-> H
    O[Logs, metrics, traces, quality checks] -. observes .-> B
    O -. observes .-> D
    O -. observes .-> I
```

**Interview design checklist:** identify users and data sources; estimate throughput, size, and latency; define correctness and availability; select storage by access pattern; protect sensitive data; plan for retries, duplicates, failures, monitoring, and cost.

## The 26 domains: top 10 interview questions each

### 1. Devices and hardware

1. **What is an embedded system?** A computer integrated into a larger device, usually designed for a specific function and constrained in power, memory, or timing.
2. **How do a CPU and GPU differ?** A CPU handles varied, sequential work efficiently; a GPU runs many similar operations in parallel.
3. **What is RAM used for?** RAM is fast, volatile working memory for active programs and data; persistent storage retains data after power-off.
4. **How do sensors produce data?** They convert physical signals—such as motion, temperature, or light—into measurable digital readings.
5. **What is an IoT device?** A connected physical device that senses or acts on its environment and exchanges data with other systems.
6. **Why do devices need firmware updates?** Updates fix defects, improve compatibility, and address security issues; signed updates and rollback plans reduce risk.
7. **What trade-offs matter in wearable design?** Battery life, comfort, sensor accuracy, connectivity, privacy, and the amount of processing performed on-device.
8. **When is edge processing useful?** When low latency, limited connectivity, reduced bandwidth, or local privacy makes sending raw data to the cloud undesirable.
9. **How would you make a sensor reading trustworthy?** Calibrate the sensor, attach units and timestamps, validate ranges, track device identity, and flag missing or implausible readings.
10. **How do hardware constraints affect software?** Limited compute, memory, power, and network availability favor compact protocols, efficient algorithms, and fault-tolerant offline behavior.

### 2. Operating systems

1. **What does an operating system do?** It manages hardware resources and provides processes, memory, files, networking, and security services to applications.
2. **What is a process?** A running program with its own address space and operating-system resources.
3. **How does a thread differ from a process?** Threads share a process's memory and resources, while separate processes are more isolated.
4. **What is virtual memory?** An abstraction that gives processes address spaces independent of physical RAM, with the OS mapping virtual pages to physical memory or storage.
5. **What is a system call?** A controlled interface through which a program requests a service from the operating-system kernel.
6. **What is a race condition?** A result that depends on the timing of concurrent operations; synchronization or safe ownership can prevent it.
7. **Why use a real-time operating system?** It provides predictable scheduling for tasks with timing deadlines, such as control systems.
8. **What is a container's relationship to the OS?** Containers isolate processes while sharing the host kernel; they are not full virtual machines.
9. **How do permissions improve security?** Users, groups, and process identities limit which resources an application can access.
10. **How would you investigate high memory usage?** Check process and system metrics, identify allocation growth or leaks, inspect workload changes, then profile before changing limits.

### 3. Application ecosystem

1. **What distinguishes a web, mobile, and desktop app?** They differ in runtime, deployment, device capabilities, offline support, and how users access them.
2. **What is SaaS?** Software delivered as a managed service, commonly accessed over a network with the provider operating the application and infrastructure.
3. **What is a single-page application?** A web app that updates much of its interface dynamically without reloading the full page for every interaction.
4. **What is a progressive web app?** A web application that uses modern browser features to provide app-like capabilities such as installability or offline behavior where supported.
5. **What is a multi-tenant application?** One deployed service serves multiple customers while logically isolating each customer's data and configuration.
6. **How should an application support offline use?** Cache only appropriate data, queue changes safely, show sync state, and resolve conflicts when connectivity returns.
7. **What is an application programming interface (API)?** A defined contract that lets software components exchange requests and responses.
8. **Why do applications need accessibility?** Accessible interfaces make tasks usable by people with different abilities and input methods, and improve robustness for all users.
9. **How do you choose a deployment model?** Match user needs, compliance, operations capacity, latency, integration, and total cost to cloud, on-premises, or hybrid options.
10. **What product metrics reveal application health?** Task success, latency, crash/error rate, retention, and availability, interpreted with user impact and context.

### 4. Frontend engineering

1. **What is the frontend responsible for?** Rendering the user interface, collecting input, presenting state, and communicating with backend services.
2. **What is semantic HTML?** Markup that expresses the meaning and structure of content, helping browsers, assistive technologies, and search tools interpret it.
3. **How do CSS and JavaScript differ?** CSS controls presentation; JavaScript implements behavior and application logic in the browser.
4. **What is responsive design?** An approach that adapts layout and interaction to varying screen sizes, orientations, and input methods.
5. **What is component-based UI development?** Building interfaces from reusable units with explicit inputs, behavior, and rendering responsibilities.
6. **Why manage frontend state carefully?** Clear state ownership prevents inconsistent views, accidental data loss, and hard-to-reproduce bugs.
7. **How should a frontend handle API errors?** Show a useful state, preserve recoverable user input, distinguish retryable failures, and avoid exposing sensitive details.
8. **What is web accessibility?** Designing and testing so people can perceive, operate, and understand the interface using diverse abilities and assistive technologies.
9. **How can frontend performance be improved?** Measure first, then reduce unnecessary JavaScript, optimize images, defer noncritical work, and avoid expensive rerenders.
10. **How should untrusted text be rendered?** Treat it as data, use safe text APIs or framework escaping, validate inputs, and avoid injecting raw HTML.

### 5. Backend engineering

1. **What is backend engineering?** Implementing server-side business rules, APIs, data access, integrations, and operational behavior.
2. **What makes an API endpoint well-designed?** A stable, documented contract with meaningful status codes, validation, authorization, and predictable error responses.
3. **What is idempotency?** Repeating the same operation has the same intended effect as performing it once; it is important for safe retries.
4. **When should work be asynchronous?** When it can complete later, is expensive, or should not block a user request; communicate its status and failure path.
5. **What is input validation?** Checking that incoming data has the expected shape, type, range, and business meaning before processing it.
6. **How do you protect an API?** Authenticate callers, authorize each action, validate inputs, rate-limit abuse, protect secrets, and log security-relevant events.
7. **What is a connection pool?** A managed set of reusable connections that reduces setup cost while limiting pressure on a downstream service.
8. **What is caching's main risk?** Stale or inconsistent values; define invalidation, expiration, and acceptable freshness explicitly.
9. **How should a backend manage dependencies?** Set timeouts, bound retries, isolate failures, and expose clear telemetry rather than waiting indefinitely.
10. **How do you version an API?** Prefer compatible evolution; introduce an explicit version or parallel contract when breaking changes cannot be avoided.

### 6. Database and storage

1. **How do relational and NoSQL databases differ?** Relational systems emphasize tables, schemas, and relational queries; NoSQL is a broad set of models optimized for different access patterns.
2. **What does ACID mean?** Atomicity, consistency, isolation, and durability describe properties of reliable database transactions.
3. **What is an index?** An auxiliary structure that speeds selected queries at the cost of storage and write/update work.
4. **What is database normalization?** Organizing relational data to reduce duplication and update anomalies; denormalization may be chosen for read performance.
5. **What is a transaction?** A group of operations treated as one logical unit, subject to the database's transaction guarantees.
6. **How do OLTP and OLAP workloads differ?** OLTP handles many operational reads/writes; OLAP supports analytical queries over larger datasets.
7. **What is a data lake versus a warehouse?** A lake stores diverse data in flexible forms; a warehouse organizes curated data for governed analytics.
8. **When is a key-value store useful?** For simple lookups by key, such as sessions, cache entries, or user preferences.
9. **How do backups differ from replication?** Backups support recovery from historical states; replication improves availability or read capacity but may copy mistakes too.
10. **How do you choose a database?** Start with access patterns, consistency, scale, operational skills, compliance, latency, and cost—not popularity.

### 7. Infrastructure

1. **What is infrastructure in a software system?** The compute, storage, network, and foundational services required to run workloads.
2. **What is virtualization?** Abstracting physical resources into isolated virtual machines or other logical resources.
3. **How do vertical and horizontal scaling differ?** Vertical scaling adds capacity to one machine; horizontal scaling adds machines or instances.
4. **What is a load balancer?** A component that distributes requests across eligible backends and can stop routing to unhealthy targets.
5. **What does high availability mean?** Designing to keep a service usable despite expected component failures, measured against an availability target.
6. **What is redundancy?** Providing alternate components or paths so a single failure does not necessarily stop the service.
7. **Why capacity-plan?** To match expected demand and growth while keeping latency, resilience, and cost within targets.
8. **What is a failure domain?** A set of resources likely to fail together, such as a host, rack, zone, or region.
9. **How do containers help operations?** They package an application and dependencies consistently, while orchestration handles placement and lifecycle.
10. **What is disaster recovery?** The processes and technical capability to restore service and data after a major disruption, guided by recovery objectives.

### 8. Cloud computing

1. **What is cloud computing?** On-demand access to configurable computing resources, commonly billed by consumption and managed through APIs.
2. **How do IaaS, PaaS, and SaaS differ?** They offer increasing provider management: infrastructure, application platform, and complete application respectively.
3. **What is a cloud region?** A geographic area containing cloud infrastructure; regions often contain multiple isolated availability zones.
4. **What is serverless computing?** A model where the provider manages server provisioning and scaling; applications still have limits, latency, and cost considerations.
5. **What is the shared responsibility model?** Provider and customer responsibilities vary by service; customers remain responsible for areas such as data access and configuration.
6. **How can cloud costs be controlled?** Tag resources, set budgets, right-size measured workloads, remove idle capacity, and review data transfer and storage lifecycle costs.
7. **What is cloud elasticity?** The ability to adjust capacity as demand changes, ideally without manual provisioning for every change.
8. **What is a managed database?** A database service where the provider operates some infrastructure tasks, while customers still choose schema, access, and retention.
9. **When is hybrid cloud appropriate?** When workload, regulatory, latency, existing investment, or connectivity requirements span private and public environments.
10. **How do you avoid cloud lock-in?** Evaluate portability needs, use standards where practical, and make deliberate trade-offs rather than treating portability as free.

### 9. Artificial intelligence and machine learning

1. **How do AI, ML, and deep learning relate?** AI is the broad field; ML learns patterns from data; deep learning uses multi-layer neural networks.
2. **What is supervised learning?** Learning a mapping from examples with known labels to predict labels or values for new examples.
3. **What is overfitting?** A model learns training-specific patterns that do not generalize; validation data and regularization help detect or reduce it.
4. **Why split training, validation, and test data?** To tune on one set and estimate final performance on an independent set, reducing optimistic evaluation.
5. **What is feature engineering?** Transforming raw data into useful model inputs while guarding against leakage and preserving reproducibility.
6. **How do precision and recall differ?** Precision measures how many positive predictions are correct; recall measures how many actual positives are found.
7. **What is model drift?** A change in data or relationships that makes deployed model performance degrade over time.
8. **What is retrieval-augmented generation (RAG)?** A pattern that retrieves relevant external content and supplies it to a generative model as context.
9. **How do you evaluate an AI feature?** Use task-specific quality measures, representative test data, safety checks, latency/cost, and ongoing human or production feedback.
10. **What are responsible-AI concerns?** Fairness, privacy, transparency, security, reliability, and accountability across data, training, deployment, and use.

### 10. Quantum computing

1. **What is a qubit?** A quantum information unit whose state can be a superposition of basis states, with measurement yielding a classical outcome.
2. **How does a qubit differ from a bit?** A bit is 0 or 1; a qubit can be described by amplitudes over 0 and 1 until measured.
3. **What is superposition?** A quantum state represented as a combination of basis states; it does not mean every answer can be read out simultaneously.
4. **What is entanglement?** A relationship between quantum states where the joint state cannot be described as independent component states.
5. **What is quantum measurement?** An operation that produces a classical result according to the state and measurement basis, changing the measured state.
6. **What is a quantum gate?** An operation that transforms one or more qubits, analogous in purpose to a logic operation but governed by quantum mechanics.
7. **What is quantum decoherence?** Loss of useful quantum behavior through interaction with the environment.
8. **What is a quantum algorithm?** A procedure using quantum operations to solve a problem; advantages are problem-specific and not universal.
9. **What is quantum error correction?** Encoding logical information across physical qubits to detect and correct certain errors despite noisy hardware.
10. **Where might quantum computing be useful?** Some simulation, optimization, or cryptographic problems are researched, but practical advantage depends on algorithms and hardware maturity.

### 11. DevOps and platform engineering

1. **What is DevOps?** A set of practices and cultural principles that improve collaboration and automate software delivery and operations.
2. **What is continuous integration?** Frequently integrating changes and automatically building and testing them to detect issues early.
3. **How does continuous delivery differ from deployment?** Delivery keeps changes releasable; continuous deployment automatically releases qualifying changes to production.
4. **What is infrastructure as code?** Managing infrastructure definitions in version-controlled, reviewable files that can be applied consistently.
5. **What is a CI/CD pipeline?** Automated stages that build, test, validate, and deliver software with controlled promotion and feedback.
6. **What is a container image?** A versioned package of filesystem layers and metadata used to create containers.
7. **What does an orchestrator do?** Schedules and manages application workloads, health, scaling, and desired state across a cluster.
8. **What is a rollback strategy?** A tested way to restore a known-good release or configuration when a deployment causes harm.
9. **What is platform engineering?** Building supported internal tools and workflows that make common development tasks safer and easier.
10. **How do you measure delivery performance?** Track lead time, deployment frequency, change failure rate, and recovery time alongside reliability and user outcomes.

### 12. Cybersecurity and privacy

1. **How do authentication and authorization differ?** Authentication establishes who or what is requesting access; authorization determines what it may do.
2. **What is least privilege?** Giving identities only the minimum permissions needed, for only as long as needed.
3. **What is encryption at rest and in transit?** At-rest encryption protects stored data; in-transit encryption protects communication over a connection.
4. **Why use multi-factor authentication?** It requires additional independent evidence of identity, reducing reliance on a single compromised credential.
5. **What is threat modeling?** Identifying assets, trust boundaries, likely threats, and mitigations early in design.
6. **What is defense in depth?** Using multiple complementary controls so one failed safeguard does not expose the entire system.
7. **What is data minimization?** Collecting and retaining only data needed for an explicit, legitimate purpose.
8. **How should secrets be managed?** Keep them out of source code and logs; use an access-controlled secret store, rotation, and auditing.
9. **What is a security incident response plan?** A practiced process to identify, contain, investigate, recover from, and learn from security incidents.
10. **How do privacy and security relate?** Security protects systems and data from threats; privacy governs appropriate collection, use, sharing, and retention of personal data.

### 13. Networking and communication

1. **What is DNS?** The naming system that resolves domain names to records such as IP addresses.
2. **How do TCP and UDP differ?** TCP provides an ordered, reliable byte stream; UDP sends datagrams with less transport-level overhead and no delivery guarantee.
3. **What is HTTP?** An application protocol for requests and responses, commonly used by browsers and APIs.
4. **What does HTTPS add?** HTTP over TLS, which provides encrypted transport and server authentication when correctly configured.
5. **What is an IP address?** A network-layer address used to route packets to an interface or endpoint.
6. **What is latency versus bandwidth?** Latency is delay; bandwidth is the capacity to transfer data per unit time.
7. **What is a subnet?** A defined range of IP addresses used to organize and route network traffic.
8. **What is a firewall?** A control that allows or blocks network traffic according to configured rules.
9. **What is an API gateway?** An entry point that can route API traffic and apply cross-cutting policies such as authentication or rate limits.
10. **How would you troubleshoot a connection failure?** Check name resolution, route/reachability, port and firewall rules, TLS, service health, and client/server logs.

### 14. Data engineering

1. **What is ETL versus ELT?** ETL transforms before loading into the destination; ELT loads raw data first and transforms within the destination platform.
2. **What is a data pipeline?** A repeatable sequence that moves, validates, transforms, and delivers data.
3. **What is batch processing?** Processing accumulated records on a schedule or in bounded groups.
4. **What is stream processing?** Processing events continuously or in short windows as they arrive.
5. **What is schema evolution?** Managing changes to data structure while maintaining compatibility for producers and consumers.
6. **What is data lineage?** A record of where data came from and how it was transformed or used.
7. **How do you improve data quality?** Define expectations for validity, completeness, uniqueness, freshness, and consistency; measure them at pipeline boundaries.
8. **What is exactly-once processing?** A desired outcome in which effects are applied once despite retries; it generally requires coordinated idempotency or transactional mechanisms.
9. **How should a pipeline handle late events?** Define event-time windows and lateness policy, then support correction or reprocessing where the use case requires it.
10. **What is a data contract?** An agreement on schema, meaning, quality, and delivery expectations between data producers and consumers.

### 15. Analytics and business intelligence

1. **What is business intelligence?** Processes and tools that turn governed data into reports, dashboards, and insights for decisions.
2. **What is a KPI?** A measurable indicator tied to a defined objective, population, calculation, and time period.
3. **What is a dimension versus a measure?** A dimension describes how to group data; a measure is a value to aggregate or analyze.
4. **What is a star schema?** A dimensional model with a central fact table connected to descriptive dimension tables.
5. **Why define metrics centrally?** Shared definitions reduce conflicting numbers and make comparisons across reports meaningful.
6. **What is cohort analysis?** Comparing groups that share a starting event or attribute over time.
7. **What is an A/B test?** A randomized comparison of variants, analyzed against a pre-defined outcome and valid experimental assumptions.
8. **How can dashboards mislead?** Poor denominators, changing definitions, selection bias, stale data, or inappropriate scales can distort interpretation.
9. **What is data visualization best practice?** Match the chart to the question, label units and time ranges, and make comparisons clear without hiding uncertainty.
10. **How do you protect BI data?** Apply access controls, row/column restrictions where needed, data classification, and safe export and sharing practices.

### 16. Multimedia and digital content

1. **What is a media codec?** A method for encoding and decoding audio or video, often trading file size against quality and compute.
2. **What is adaptive bitrate streaming?** Delivering media in multiple quality levels and selecting among them as bandwidth and device capability change.
3. **Why use a content delivery network (CDN)?** It caches content closer to users, often reducing delivery latency and origin load.
4. **What is a media container?** A file format that packages streams and metadata; it is distinct from the codec used to encode a stream.
5. **How do image formats differ?** Formats vary in compression, transparency, animation, quality, and browser or tool support.
6. **What is transcoding?** Converting media into another codec, bitrate, resolution, or format for compatibility or delivery.
7. **How can media metadata help?** It supports search, organization, rights management, accessibility, and automated processing.
8. **Why provide captions and transcripts?** They improve accessibility, searchability, and usability in sound-sensitive contexts.
9. **What is a digital asset workflow?** Ingest, validate, transform, catalog, store, protect, and deliver media with lifecycle and rights controls.
10. **How do you protect media delivery?** Use authorization where appropriate, signed or expiring access, origin protection, and controls against unauthorized reuse.

### 17. Software testing and quality

1. **What is unit testing?** Testing a small unit of behavior in isolation from most external dependencies.
2. **What is integration testing?** Testing interactions between components, such as an application and its database or API.
3. **What is end-to-end testing?** Exercising a user-visible flow across multiple system layers.
4. **What is regression testing?** Re-running checks to ensure changes have not broken previously working behavior.
5. **What is a test pyramid?** A guideline to use many fast, focused tests and fewer slower, broad tests, balanced for the system.
6. **What is a flaky test?** A test whose outcome varies without a relevant code change; investigate timing, shared state, and external dependencies.
7. **What is performance testing?** Measuring behavior under defined workloads, including latency, throughput, resource use, and stability.
8. **What is security testing?** Evaluating whether controls resist misuse and vulnerabilities using methods appropriate to the system and authorization.
9. **What is test-driven development?** A workflow of writing a failing test, implementing the behavior, and refactoring while keeping tests passing.
10. **How do you choose test data?** Use representative, boundary, and failure cases; avoid exposing real personal or confidential data unnecessarily.

### 18. Observability and monitoring

1. **What is observability?** The ability to infer a system's internal state from emitted signals and investigate unexpected behavior.
2. **How do logs, metrics, and traces differ?** Logs record events, metrics summarize measurements over time, and traces show a request's path across components.
3. **What is a service-level indicator (SLI)?** A measured quantity reflecting service behavior, such as successful request rate or latency.
4. **What is an SLO?** A target for an SLI over a defined period; it helps balance reliability work and feature delivery.
5. **What is an alert?** A notification that calls for action when a meaningful condition is met, ideally with clear ownership and runbook guidance.
6. **What is high-cardinality telemetry?** Data with many unique label values; it can increase cost and overwhelm monitoring systems.
7. **What should a useful dashboard show?** User-relevant health, trends, dependencies, and actionable context rather than every available metric.
8. **How do distributed traces help?** They correlate work across services and reveal where time is spent or where failures occur.
9. **How do you reduce noisy alerts?** Alert on user-impacting symptoms, tune thresholds using data, group related alerts, and review false positives.
10. **Why correlate telemetry?** Shared request IDs, timestamps, and service context make it possible to connect a user symptom to logs, metrics, and traces.

### 19. Distributed systems

1. **What is a distributed system?** Multiple independent computers coordinate over a network to provide a combined service.
2. **Why are network calls different from local calls?** They can be delayed, lost, duplicated, reordered, or fail independently.
3. **What is eventual consistency?** Replicas may temporarily differ but are expected to converge if updates stop and communication recovers.
4. **What is the CAP trade-off?** During a network partition, a distributed data system must choose between strong consistency and availability for affected operations.
5. **What is a message queue?** A buffer that decouples producers and consumers and enables asynchronous processing.
6. **What is a saga?** A sequence of local transactions with compensating actions for coordinating a long-running workflow.
7. **How do retries cause problems?** They can amplify overload or repeat non-idempotent effects; use bounded retries, backoff, jitter, and idempotency.
8. **What is a circuit breaker?** A mechanism that temporarily stops calls to a failing dependency so the caller can fail fast or use a fallback.
9. **Why is time difficult in distributed systems?** Clocks drift and events arrive out of order; timestamps alone do not prove causal ordering.
10. **How do you design for partial failure?** Set timeouts, isolate dependencies, define degraded behavior, persist progress when needed, and observe recovery.

### 20. Software architecture

1. **What is software architecture?** The important structures and decisions that shape a system's behavior, quality attributes, and evolution.
2. **What are non-functional requirements?** Quality goals such as latency, availability, security, scalability, and maintainability.
3. **What is a monolith?** An application deployed as a cohesive unit; it can be modular and is often simpler to operate early on.
4. **When are microservices useful?** When independent deployment, ownership, or scaling benefits outweigh the added operational and communication complexity.
5. **What is domain-driven design?** A way to align software models and boundaries with the business domain and shared language.
6. **What is a design pattern?** A reusable approach to a recurring design problem, not a requirement to add abstraction everywhere.
7. **How do you choose synchronous versus asynchronous integration?** Use synchronous calls for immediate responses; use events or queues when decoupling and deferred work are valuable.
8. **What is loose coupling?** Components depend on stable contracts rather than each other's internal implementation.
9. **How do you document an architecture decision?** Record context, chosen option, alternatives, consequences, and conditions that would trigger reconsideration.
10. **How do you evaluate an architecture?** Trace key user journeys and failure cases against measurable requirements, costs, and operational capacity.

### 21. Automation and robotics

1. **What is industrial automation?** Using control systems and machines to perform or assist repeatable industrial tasks.
2. **What is a robot's control loop?** A repeated cycle of sensing the environment, computing a decision, and issuing an action.
3. **What is robotic process automation (RPA)?** Software automation of repetitive, rule-based tasks through application interfaces or workflows.
4. **How does a robot use sensor data?** It filters and interprets readings to estimate state, detect conditions, and guide safe actions.
5. **What is a digital twin?** A digital representation connected to information about a physical asset or process; its usefulness depends on data quality and synchronization.
6. **Why is deterministic timing important in control?** Delayed actions can make physical behavior unsafe or unstable, so timing bounds and fail-safe behavior matter.
7. **How should automation failures be handled?** Detect faults, stop or enter a safe mode, log context, notify an operator, and provide recovery procedures.
8. **What is human-in-the-loop automation?** A workflow where people review, approve, or correct selected automated decisions.
9. **How do you measure automation success?** Consider throughput, error rate, safety, downtime, maintainability, and total cost—not just tasks automated.
10. **What is the role of simulation?** It tests logic and edge cases in a controlled environment before deployment to physical systems.

### 22. Blockchain and Web3

1. **What is a blockchain?** A replicated ledger where participants agree on ordered records using a protocol and cryptographic techniques.
2. **What is a distributed ledger?** A record shared across participants; not every distributed ledger uses a blockchain.
3. **What is a consensus mechanism?** A protocol by which network participants agree on valid state and transaction ordering.
4. **What is a smart contract?** Code executed by a blockchain platform under its rules, often controlling digital assets or on-chain state.
5. **What is a wallet?** Software or hardware that manages keys used to authorize blockchain actions; the wallet does not itself hold on-chain assets.
6. **Why are private keys sensitive?** Anyone controlling a key may be able to authorize actions associated with it; protect, back up, and scope key access carefully.
7. **What is a gas fee?** A fee for computation or transaction resources on networks that use such a mechanism.
8. **Why are blockchain records hard to change?** Protocols make accepted history costly or difficult to rewrite; immutability is not absolute and varies by system.
9. **What are blockchain trade-offs?** Decentralization and shared verification can add latency, cost, complexity, and governance challenges.
10. **When is a blockchain unnecessary?** When trusted participants can use a conventional database more simply and meet the same audit and coordination needs.

### 23. Digital business and e-commerce

1. **What are the core parts of an e-commerce flow?** Product discovery, cart, checkout, payment, fulfillment, notification, and returns.
2. **How should inventory be represented?** Track available, reserved, and committed quantities with atomic updates or reconciliation to prevent overselling.
3. **Why separate order and payment state?** They are related but distinct processes; explicit state transitions and reconciliation handle asynchronous outcomes.
4. **What is a payment idempotency key?** A client-provided unique value that helps a payment service recognize retries as the same intended operation.
5. **What is a supply chain system?** Software and processes coordinating sourcing, inventory, fulfillment, logistics, and related information.
6. **What do ERP and CRM systems manage?** ERP supports core business operations and resources; CRM manages customer relationships and interactions.
7. **How does personalization create value?** Relevant ranking or recommendations can reduce discovery effort, but need privacy safeguards and quality measurement.
8. **What is conversion rate?** The share of a defined audience completing a specified action; the denominator and time window must be explicit.
9. **How can checkout reliability be improved?** Keep the flow observable, protect against duplicate submissions, handle payment failures clearly, and test dependencies.
10. **How do you design an order lifecycle?** Model explicit states and valid transitions, record auditable events, and reconcile with payment and fulfillment providers.

### 24. Research and emerging technology

1. **What is edge computing?** Processing data near where it is generated to reduce latency, bandwidth use, or dependence on a remote cloud.
2. **What is a digital twin?** A data-informed model of a physical entity or process used to understand or simulate its behavior.
3. **What is spatial computing?** Computing that understands or uses 3D space and context, often combining sensors, mapping, and interactive interfaces.
4. **What is bioinformatics?** Applying computation and data analysis to biological data such as sequences, structures, and clinical observations.
5. **How do you evaluate an emerging technology?** Define a real problem, run a bounded proof of concept, compare alternatives, measure risks and cost, and decide using evidence.
6. **What is an experimental hypothesis?** A testable statement that predicts an outcome and can be evaluated through a defined method.
7. **Why reproduce research results?** Reproducibility helps distinguish robust findings from effects caused by data, code, or experimental differences.
8. **What is synthetic data?** Artificially generated data designed to resemble selected properties of real data; it still needs privacy and quality evaluation.
9. **What is an edge-cloud architecture?** A division of work between local devices and remote services based on latency, connectivity, privacy, and compute needs.
10. **How should research prototypes become products?** Add reliability, security, data governance, support, monitoring, and maintainability before relying on them operationally.

### 25. Healthcare technology

1. **What is an electronic health record (EHR)?** A digital system for documenting and exchanging patient health information across care workflows.
2. **Why is healthcare interoperability difficult?** Systems use different formats, terminology, identities, and workflows; standards and governance improve exchange.
3. **What is HL7 FHIR?** A standard for exchanging healthcare information using resources and modern web-oriented interfaces.
4. **Why is patient identity matching important?** Incorrect matches can combine records for different people or fragment one person's history.
5. **How should health data be protected?** Apply access controls, encryption, audit trails, data minimization, retention rules, and applicable regulations.
6. **What is clinical decision support?** Software that presents relevant information or recommendations to aid clinical decisions; clinicians need context and oversight.
7. **What is medical image metadata used for?** It records context such as modality and acquisition details that support interpretation, storage, and exchange.
8. **How do wearable health readings differ from diagnoses?** Consumer sensor measurements can be noisy and are not automatically clinical diagnoses; communicate limitations clearly.
9. **What is a healthcare audit trail?** A record of access and changes that supports accountability, investigations, and compliance.
10. **How should clinical software be evaluated?** Validate safety, usability, data quality, workflow fit, performance across populations, and the consequences of errors.

### 26. Banking and finance

1. **What is a financial ledger?** An ordered record of debits and credits that supports balances, reconciliation, and auditability.
2. **What is double-entry bookkeeping?** Each transaction records balanced debits and credits across accounts, helping preserve accounting consistency.
3. **What does transaction atomicity mean?** A transaction is applied completely or not at all according to the system's guarantees.
4. **What is reconciliation?** Comparing records from different systems or parties to identify and resolve discrepancies.
5. **What is fraud detection?** Identifying suspicious patterns using rules, statistical methods, or models, with controls for false positives and review.
6. **What is credit scoring?** Estimating credit risk from relevant data under applicable fairness, transparency, and regulatory requirements.
7. **Why is auditability critical in finance?** Decisions and transactions need traceable evidence for accountability, dispute resolution, and regulation.
8. **What is settlement?** The process by which a financial transaction is finalized and obligations between parties are discharged.
9. **How do you prevent duplicate financial operations?** Use unique operation identifiers, idempotent processing, durable state transitions, and reconciliation.
10. **How should financial data be secured?** Use least privilege, strong authentication, encryption, monitoring, segregation of duties, and tested incident procedures.

## Product architecture examples

These are **conceptual reference flows**, not claims about the proprietary internals of the named products. Each illustrates how data enables a user-facing outcome.

### Amazon-style e-commerce

```mermaid
flowchart LR
    U[Shopper] --> C[Catalog and search]
    C --> R[Product ranking]
    U --> Cart[Cart and checkout]
    Cart --> O[Order service]
    O --> P[Payment provider]
    O --> I[Inventory]
    O --> F[Fulfillment and delivery]
    Events[Clicks, searches, orders] --> D[(Analytics / lake)]
    D --> R
```

**Data lesson:** catalog, inventory, clickstream, and order data serve different workloads. Protect the checkout path with idempotent operations and reconcile asynchronous payment and fulfillment updates.

### YouTube-style video platform

```mermaid
flowchart LR
    Creator --> Upload[Upload and validation]
    Upload --> Encode[Transcode to renditions]
    Encode --> Media[(Object storage)]
    Media --> CDN[CDN]
    Viewer --> CDN
    Viewer --> Events[Playback events]
    Events --> Stream[Stream processing]
    Stream --> Rank[Recommendations and analytics]
```

**Data lesson:** media bytes, metadata, and playback events need different storage and processing paths. Adaptive streaming and a CDN help serve different devices and network conditions.

### GitHub-style collaboration platform

```mermaid
flowchart LR
    Dev[Developer] --> Web[Web / API]
    Web --> Repo[Repository and version control]
    Web --> Review[Issues and pull requests]
    Repo --> Event[Change events]
    Event --> CI[CI runners]
    CI --> Checks[Checks and artifacts]
    Checks --> Review
```

**Data lesson:** source history, review discussion, and build artifacts are related but distinct records. Event-driven checks connect them while preserving traceability.

### Google Maps-style mapping

```mermaid
flowchart LR
    Sources[Road data, imagery, traffic signals] --> Ingest[Ingest and validate]
    Ingest --> Geo[(Geospatial data store)]
    Live[Location and traffic events] --> Stream[Stream processing]
    Stream --> Geo
    User[Map request] --> Route[Routing and search]
    Geo --> Route
    Route --> User
```

**Data lesson:** freshness, geospatial indexing, and location privacy are central. A route is computed from changing map and traffic data, not from a static image alone.

### Netflix-style streaming

```mermaid
flowchart LR
    Studio[Content ingest] --> Encode[Transcoding and quality checks]
    Encode --> Store[(Media storage)]
    Store --> CDN[Delivery network]
    Viewer --> CDN
    Viewer --> Telemetry[Playback telemetry]
    Telemetry --> Analytics[Quality analytics]
    Analytics --> Playback[Playback optimization]
```

**Data lesson:** content delivery and playback telemetry form a feedback loop. Measure startup delay, buffering, and playback failures by device and network conditions.

### Wearable technology

```mermaid
flowchart LR
    Sensor[Wearable sensors] --> Edge[On-device filtering]
    Edge --> Phone[Phone app]
    Phone --> Cloud[Sync service]
    Cloud --> Trends[Personal trends]
    Cloud --> User[User dashboard]
    Consent[Consent and access controls] -. governs .-> Edge
    Consent -. governs .-> Cloud
```

**Data lesson:** minimize collection, explain measurement limitations, secure device-to-cloud sync, and make consent and deletion behavior understandable.

## Small code patterns with big data impact

**Validate and normalize before storing:** validation at the boundary prevents malformed measurements from silently contaminating downstream analytics.

```python
def normalize_reading(payload):
    value = float(payload["value"])
    unit = payload["unit"].strip().lower()
    if not -50 <= value <= 200:
        raise ValueError("reading outside supported range")
    return {
        "device_id": str(payload["device_id"]),
        "value": value,
        "unit": unit,
        "observed_at": payload["observed_at"],
    }
```

**Aggregate with an explicit denominator:** definitions make metrics reproducible and prevent ambiguous dashboard numbers.

```sql
SELECT
    DATE_TRUNC('day', created_at) AS day,
    COUNT(*) FILTER (WHERE status = 'completed') * 1.0
        / NULLIF(COUNT(*), 0) AS completion_rate
FROM orders
WHERE created_at >= :start_time
  AND created_at < :end_time
GROUP BY 1
ORDER BY 1;
```

**Make retries safe:** a stable idempotency key helps avoid creating duplicate orders when a request is retried after a timeout.

```text
POST /orders
Idempotency-Key: client-generated-unique-operation-id

{ "cart_id": "cart-123" }
```

The service should persist the key with the operation result and return the same logical outcome for a repeated request using that key.

**Practical data-quality checks:** reject or quarantine invalid records, count failures, and alert on meaningful changes in freshness or completeness instead of silently dropping data.

## Quick glossary

| Term | Pocket definition |
|---|---|
| API | A contract through which software components communicate. |
| Availability | The proportion of time a service meets its defined usability criteria. |
| Cache | A faster, usually temporary copy used to reduce repeated work or latency. |
| Data governance | Policies and accountability for data quality, access, meaning, and lifecycle. |
| Encryption | Transforming data so it is unreadable without the appropriate key. |
| Event | A record that something happened, typically with time and context. |
| Latency | The time taken for an operation or response. |
| Schema | The structure and meaning of data fields and relationships. |
| Throughput | The amount of work or data processed per unit of time. |
| Trade-off | A deliberate choice where improving one quality may affect another. |

## References and further reading

Prefer primary documentation for implementation details; cloud services and standards evolve.

- **Web and accessibility:** [MDN Web Docs](https://developer.mozilla.org/), [W3C Web Accessibility Initiative](https://www.w3.org/WAI/)
- **Operating systems and Linux:** [Linux kernel documentation](https://docs.kernel.org/)
- **Cloud:** [AWS Architecture Center](https://aws.amazon.com/architecture/), [Microsoft Azure Architecture Center](https://learn.microsoft.com/azure/architecture/), [Google Cloud Architecture Center](https://cloud.google.com/architecture)
- **AI and ML:** [Google Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course), [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- **Quantum:** [IBM Quantum Learning](https://learning.quantum.ibm.com/)
- **DevOps and containers:** [GitHub Actions documentation](https://docs.github.com/actions), [Kubernetes documentation](https://kubernetes.io/docs/)
- **Security and privacy:** [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework), [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- **Networking:** [MDN HTTP](https://developer.mozilla.org/docs/Web/HTTP), [Cloudflare Learning Center](https://www.cloudflare.com/learning/)
- **Data engineering and analytics:** [Apache Kafka documentation](https://kafka.apache.org/documentation/), [dbt documentation](https://docs.getdbt.com/)
- **Multimedia:** [MDN Media guides](https://developer.mozilla.org/docs/Web/Media)
- **Observability:** [OpenTelemetry documentation](https://opentelemetry.io/docs/)
- **Distributed systems:** [Martin Fowler's architecture articles](https://martinfowler.com/architecture/)
- **Blockchain:** [Ethereum documentation](https://ethereum.org/developers/docs/)
- **Healthcare:** [HL7 FHIR](https://www.hl7.org/fhir/)
- **Finance and payments:** [PCI Security Standards Council](https://www.pcisecuritystandards.org/)
- **Product examples:** [Amazon Web Services Architecture](https://aws.amazon.com/architecture/), [YouTube Help](https://support.google.com/youtube/), [GitHub Docs](https://docs.github.com/), [Google Maps Platform documentation](https://developers.google.com/maps/documentation), [Netflix TechBlog](https://netflixtechblog.com/)

---

**Remember:** data is not valuable merely because it exists. It becomes valuable when it is accurate, timely, secure, understandable, and used to improve a decision or experience.