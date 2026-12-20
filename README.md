# Awesome-Middleware-Service-Orchestration

# Top Middleware & Service Orchestration Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Enterprise Integration Patterns (EIP), Durable Workflow Engines, BPMN 2.0 Orchestration, API Gateways & Event-Driven Brokers*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms / proprietary enterprise middleware suites** and **open-source projects** for **Middleware & Service Orchestration**. These platforms connect heterogeneous microservices, legacy ERPs, SaaS APIs, and message brokers—implementing Enterprise Integration Patterns (EIP), stateful Saga transactions, durable workflow execution, BPMN 2.0 process automation, protocol mediation, and event-driven choreography.

**Examples** include Oracle SOA Suite, MuleSoft Anypoint, Camunda, Temporal, TIBCO BusinessWorks, IBM App Connect, WSO2, Boomi, Software AG webMethods, and Red Hat Fuse (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for Java/cloud-native integration frameworks (Apache Camel, Spring Integration), durable execution engines (Temporal, Conductor, Cadence, Restate, Hatchet), BPMN/DMN workflow engines (Camunda/Zeebe, Flowable, Activiti), cloud-native iPaaS (Apache Karavan, WSO2 Micro Integrator, n8n), and event-driven meshes (Dapr, Apache Kafka, NATS) — ideal for integration architects, distributed systems engineers, and platform teams.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle SOA Suite & Integration Cloud (OIC)](https://oracle.com)**  
  Enterprise middleware and integration suite uniting BPEL process orchestration, Oracle Service Bus (OSB), B2B EDI gateways, and prebuilt ERP adapters.

- **[MuleSoft Anypoint Platform](https://mulesoft.com)**  
  Unified API-led connectivity, ESB runtime, and iPaaS platform enabling organizations to design, orchestrate, and govern microservices and legacy integrations.

- **[Camunda Platform 8 (SaaS)](https://camunda.com)**  
  Cloud-native process orchestration platform combining visual BPMN 2.0 workflows, DMN decision tables, human task management, and high-throughput Zeebe execution.

- **[Temporal Cloud](https://temporal.io)**  
  Managed durable execution service ensuring long-running microservice sagas, retries, timers, and compensation logic survive network and compute failures.

- **[TIBCO BusinessWorks](https://tibco.com)**  
  Enterprise integration platform supporting visual service orchestration, event-driven messaging, and hybrid cloud deployment.

- **[IBM App Connect](https://ibm.com)**  
  Enterprise integration and ESB platform offering low-code visual flows, extensive SaaS/mainframe connectors, and event-driven API orchestration.

- **[WSO2 Integration Platform (Choreo / Micro Integrator)](https://wso2.com)**  
  API-first integration, ESB, and internal developer platform supporting low-code service mediation, GraphQL/REST composition, and identity governance.

- **[Boomi Enterprise Platform](https://boomi.com)**  
  Cloud-native iPaaS uniting application integration, API management, master data hub, event streams, and low-code workflow automation.

- **[Software AG webMethods](https://softwareag.com)**  
  Hybrid integration, B2B gateway, and API management suite connecting on-premises mainframes, ERPs, and cloud microservices.

- **[Red Hat Fuse / Application Foundations](https://redhat.com)**  
  Enterprise distributed integration platform built on Apache Camel, Apache Kafka, and Kubernetes for cloud-native service orchestration.

## Open-Source GitHub Projects

- **[Apache Camel (`apache/camel`)](https://github.com)**  
  Industry-standard open-source integration framework implementing all Enterprise Integration Patterns (EIP) with 300+ components and connectors for Spring Boot, Quarkus, and Kafka.

- **[Apache Camel Karavan (`apache/camel-karavan`)](https://github.com)**  
  Visual low-code integration designer and runtime built on Apache Camel enabling drag-and-drop EIP service orchestration directly on Kubernetes and Docker.

- **[Temporal (`temporalio/temporal`)](https://github.com)**  
  MIT-licensed durable execution platform enabling developers to write fault-tolerant microservice orchestrations and Sagas as native code in Go, Java, TypeScript, Python, .NET, and PHP.

- **[Conductor (`conductor-oss/conductor`)](https://github.com)**  
  Apache-2.0 distributed microservice and AI agent orchestration engine created at Netflix supporting JSON DSL workflows, polyglot workers, and visual execution graphs.

- **[Zeebe / Camunda (`camunda/camunda`)](https://github.com)**  
  Source-available/open-source horizontally scalable BPMN 2.0 workflow and DMN decision engine engineered for cloud-native microservice orchestration.

- **[Flowable (`flowable/flowable-engine`)](https://github.com)**  
  Apache-2.0 compact and high-performance Java business process engine supporting BPMN 2.0, CMMN case management, and DMN decision tables.

- **[Activiti (`Activiti/Activiti`)](https://github.com)**  
  Open-source lightweight workflow and Business Process Management (BPM) platform designed for cloud-native Spring Boot and Kubernetes deployments.

- **[WSO2 Micro Integrator (`wso2/micro-integrator`)](https://github.com)**  
  Apache-2.0 cloud-native ESB and integration runtime featuring a VS Code visual flow designer, protocol mediation, and prebuilt enterprise connectors.

- **[Spring Integration (`spring-projects/spring-integration`)](https://github.com)**  
  Open-source extension of the Spring programming model providing lightweight messaging, channels, routers, transformers, and adapters inside Java applications.

- **[Dapr (`dapr/dapr`)](https://github.com)**  
  CNCF graduated distributed application runtime providing portable building blocks for service-to-service invocation, durable workflows, pub/sub messaging, and state management.

- **[Restate (`restatedev/restate`)](https://github.com)**  
  Open-source Rust distributed durable execution runtime turning standard HTTP/gRPC handlers into resilient, exactly-once stateful workflows and virtual objects.

- **[Uber Cadence (`cadence-workflow/cadence`)](https://github.com)**  
  MIT-licensed distributed, scalable, durable workflow orchestration engine created at Uber for fault-tolerant asynchronous business logic.

- **[Hatchet (`hatchet-dev/hatchet`)](https://github.com)**  
  MIT-licensed distributed, fault-tolerant task queue and DAG workflow orchestrator backed by PostgreSQL with built-in concurrency, rate limiting, and retries.

- **[Apache Kafka (`apache/kafka`)](https://github.com)**  
  Distributed event streaming platform serving as the high-throughput event backbone for asynchronous microservice choreography and CDC pipelines.

- **[NATS (`nats-io/nats-server`)](https://github.com)**  
  CNCF lightweight, high-performance connective tissue for distributed microservices supporting request-reply, pub/sub, JetStream persistence, and key-value stores.

- **[Kong Gateway (`Kong/kong`)](https://github.com)**  
  Cloud-native open-source API gateway and service connectivity layer handling traffic routing, rate limiting, authentication, and plugin-based mediation.

- **[Apache APISIX (`apache/apisix`)](https://github.com)**  
  Dynamic, real-time, high-performance Apache open-source API gateway featuring hot-reloading routes, gRPC transcoding, and multi-protocol orchestration.

- **[n8n (`n8n-io/n8n`)](https://github.com)**  
  Self-hostable visual workflow and integration automation tool with 400+ service connectors, webhook triggers, custom JavaScript/Python nodes, and AI agent flows.

### Additional Strong Open-Source Options

- **[LittleHorse (`littlehorse-enterprises/littlehorse`)](https://github.com)** for a Kafka-backed microservice orchestration engine with native Java, Go, Python, and C# SDKs.
- **[Kestra (`kestra-io/kestra`)](https://github.com)** for an Apache-2.0 declarative YAML workflow and event-driven data/service orchestrator with hundreds of plugins.
- **[Apache ServiceMix & Karaf (`apache/karaf`)](https://github.com)** for modular OSGi runtime containers powering classic enterprise ESB deployments.
- **[Benthos / Redpanda Connect (`redpanda-data/connect`)](https://github.com)** for a declarative, stateless stream processor and connector bridge mediating between 200+ protocols.
- **[KrakenD (`krakend/krakend-ce`)](https://github.com)** for an ultra-fast stateless Go API Gateway specializing in Backend-for-Frontend (BFF) response aggregation.

**Frameworks for building custom systems**: Combine **Apache Camel + Karavan** (for EIP protocol mediation) with **Temporal / Conductor / Flowable** (for stateful Sagas & BPMN), **Dapr + NATS / Kafka** (for event-driven messaging), and **Kong / Apache APISIX** for a complete, vendor-independent middleware and service orchestration stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer
