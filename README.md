<div align="center">

![Awesome Middleware & Service Orchestration Banner](assets/banner.svg)

<br/>

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://github.com/ishandutta2007/Awesome-Middleware-Service-Orchestration/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Middleware-Service-Orchestration?style=flat-square&color=yellow" alt="GitHub_Stars"/></a>
<a href="https://github.com/ishandutta2007/Awesome-Middleware-Service-Orchestration/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Middleware-Service-Orchestration?style=flat-square&color=blue" alt="GitHub Forks"/></a>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

</div>

# 🚀 Awesome Middleware & Service Orchestration

## 🌐 Top Middleware & Service Orchestration Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Enterprise Integration Patterns (EIP), Durable Workflow Engines, BPMN 2.0 Orchestration, API Gateways & Event-Driven Brokers*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms / proprietary enterprise middleware suites** and **open-source projects** for **Middleware & Service Orchestration**. These platforms connect heterogeneous microservices, legacy ERPs, SaaS APIs, and message brokers—implementing Enterprise Integration Patterns (EIP), stateful Saga transactions, durable workflow execution, BPMN 2.0 process automation, protocol mediation, and event-driven choreography.

**Examples** include Oracle SOA Suite, MuleSoft Anypoint, Camunda, Temporal, TIBCO BusinessWorks, IBM App Connect, WSO2, Boomi, Software AG webMethods, and Red Hat Fuse (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for Java/cloud-native integration frameworks (Apache Camel, Spring Integration), durable execution engines (Temporal, Conductor, Cadence, Restate, Hatchet), BPMN/DMN workflow engines (Camunda/Zeebe, Flowable, Activiti), cloud-native iPaaS (Apache Karavan, WSO2 Micro Integrator, n8n), and event-driven meshes (Dapr, Apache Kafka, NATS) — ideal for integration architects, distributed systems engineers, and platform teams.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [💻 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [☕ Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global enterprise middleware, iPaaS, and service orchestration market is estimated at **$15B–$20B+ annually** and is projected to grow at a **13%–16% CAGR** through 2030, driven by microservices adoption, hybrid-cloud integration, and AI agentic workflow automation. The sector is **moderately fragmented**: while legacy enterprise suites (IBM, Oracle, Salesforce/MuleSoft) hold significant market share in regulated industries, cloud-native durable execution engines (Temporal, Restate) and open-source automation tools (n8n, Kestra, Dapr) are rapidly capturing developer mindshare rather than allowing a single winner-take-all monopoly.

---

## ☁️ SaaS / Hosted Platforms

*(Sorted by Company Size / Revenue / Valuation — Descending)*

| Platform | Description | Starting Pricing | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[IBM App Connect](https://ibm.com)** | Enterprise integration and ESB platform offering low-code visual flows, extensive SaaS/mainframe connectors, and event-driven API orchestration. | **$498/month** (Standard VPC capacity) | **Free forever (Lite)**: up to 10 flows and 1,000,000 API calls/month | **~$62.8B** annual revenue (IBM Corp) |
| **[Oracle SOA Suite & Integration Cloud (OIC)](https://oracle.com)** | Enterprise middleware and integration suite uniting BPEL process orchestration, Oracle Service Bus (OSB), B2B EDI gateways, and prebuilt ERP adapters. | **$0.6452/hour** per 5K messages (BYOL) or ~$1,000/mo OCPU | **30-day free trial** with $300 in Oracle Cloud credits | **~$53.0B** annual revenue (Oracle Corp) |
| **[Red Hat Fuse / Application Foundations](https://redhat.com)** | Enterprise distributed integration platform built on Apache Camel, Apache Kafka, and Kubernetes for cloud-native service orchestration. | **$1,000/year** per 2-core standard subscription | **60-day free evaluation trial** with full Application Foundations access | **~$3.4B+** annual revenue (Red Hat) |
| **[MuleSoft Anypoint Platform](https://mulesoft.com)** | Unified API-led connectivity, ESB runtime, and iPaaS platform enabling organizations to design, orchestrate, and govern microservices and legacy integrations. | **$45,000/year** (Anypoint Integration Starter) | **30-day free trial** with Anypoint Studio and CloudHub sandbox | **~$1.5B+** ARR (Salesforce MuleSoft) |
| **[Boomi Enterprise Platform](https://boomi.com)** | Cloud-native iPaaS uniting application integration, API management, master data hub, event streams, and low-code workflow automation. | **$550/month** (Professional tier, 2 connections) | **30-day free trial** with unlimited test integrations in sandbox | **~$500M+** revenue (~$4B valuation) |
| **[TIBCO BusinessWorks](https://tibco.com)** | Enterprise integration platform supporting visual service orchestration, event-driven messaging, and hybrid cloud deployment. | **$1,500/month** per container/app node | **30-day free trial** of TIBCO Cloud Integration | **~$400M+** estimated integration revenue |
| **[Software AG webMethods](https://softwareag.com)** | Hybrid integration, B2B gateway, and API management suite connecting on-premises mainframes, ERPs, and cloud microservices. | **$400/month** (webMethods.io Integration) | **Free forever**: up to 10,000 transactions/month and 2 active workflows | **~$400M+** revenue (€2.13B IBM acquisition) |
| **[Temporal Cloud](https://temporal.io)** | Managed durable execution service ensuring long-running microservice sagas, retries, timers, and compensation logic survive network and compute failures. | **$100/month** (Essentials, includes 1M actions; $50/1M after) | **$1,000 free cloud credits** (valid 1 year) or 1M actions/month trial | **~$1.5B** valuation |
| **[Camunda Platform 8 (SaaS)](https://camunda.com)** | Cloud-native process orchestration platform combining visual BPMN 2.0 workflows, DMN decision tables, human task management, and high-throughput Zeebe execution. | **$99/month** (Starter plan, includes 50K process instances) | **30-day free trial**: 1 cluster, 50K process instances, 5 users | **~$100M+** ARR (~$500M+ valuation) |
| **[WSO2 Integration Platform (Choreo)](https://wso2.com)** | API-first integration, ESB, and internal developer platform supporting low-code service mediation, GraphQL/REST composition, and identity governance. | **$150/month** (Choreo Developer tier) | **Free forever**: up to 5 components, 100K requests/month, 1GB RAM | **~$80M+** estimated annual revenue |

---

## 💻 Open-Source GitHub Projects

*(Sorted by GitHub_Stars — Descending)*

- **[n8n (`n8n-io/n8n`)](https://github.com/n8n-io/n8n)** [![GitHub_Stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers)  
  Self-hostable visual workflow and integration automation tool with 400+ service connectors, webhook triggers, custom JavaScript/Python nodes, and AI agent flows.

- **[Kong Gateway (`Kong/kong`)](https://github.com/Kong/kong)** [![GitHub_Stars](https://img.shields.io/github/stars/Kong/kong?style=social&color=white)](https://github.com/Kong/kong/stargazers)  
  Cloud-native open-source API gateway and service connectivity layer handling traffic routing, rate limiting, authentication, and plugin-based mediation.

- **[Apache Kafka (`apache/kafka`)](https://github.com/apache/kafka)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/kafka?style=social&color=white)](https://github.com/apache/kafka/stargazers)  
  Distributed event streaming platform serving as the high-throughput event backbone for asynchronous microservice choreography and CDC pipelines.

- **[Conductor (`conductor-oss/conductor`)](https://github.com/conductor-oss/conductor)** [![GitHub_Stars](https://img.shields.io/github/stars/conductor-oss/conductor?style=social&color=white)](https://github.com/conductor-oss/conductor/stargazers)  
  Apache-2.0 distributed microservice and AI agent orchestration engine created at Netflix supporting JSON DSL workflows, polyglot workers, and visual execution graphs.

- **[Kestra (`kestra-io/kestra`)](https://github.com/kestra-io/kestra)** [![GitHub_Stars](https://img.shields.io/github/stars/kestra-io/kestra?style=social&color=white)](https://github.com/kestra-io/kestra/stargazers)  
  Apache-2.0 declarative YAML workflow and event-driven data/service orchestrator with hundreds of plugins.

- **[Dapr (`dapr/dapr`)](https://github.com/dapr/dapr)** [![GitHub_Stars](https://img.shields.io/github/stars/dapr/dapr?style=social&color=white)](https://github.com/dapr/dapr/stargazers)  
  CNCF graduated distributed application runtime providing portable building blocks for service-to-service invocation, durable workflows, pub/sub messaging, and state management.

- **[Temporal (`temporalio/temporal`)](https://github.com/temporalio/temporal)** [![GitHub_Stars](https://img.shields.io/github/stars/temporalio/temporal?style=social&color=white)](https://github.com/temporalio/temporal/stargazers)  
  MIT-licensed durable execution platform enabling developers to write fault-tolerant microservice orchestrations and Sagas as native code in Go, Java, TypeScript, Python, .NET, and PHP.

- **[NATS (`nats-io/nats-server`)](https://github.com/nats-io/nats-server)** [![GitHub_Stars](https://img.shields.io/github/stars/nats-io/nats-server?style=social&color=white)](https://github.com/nats-io/nats-server/stargazers)  
  CNCF lightweight, high-performance connective tissue for distributed microservices supporting request-reply, pub/sub, JetStream persistence, and key-value stores.

- **[Windmill (`windmill-labs/windmill`)](https://github.com/windmill-labs/windmill)** [![GitHub_Stars](https://img.shields.io/github/stars/windmill-labs/windmill?style=social&color=white)](https://github.com/windmill-labs/windmill/stargazers)  
  Open-source developer platform and workflow engine to turn scripts into workflows and UIs in Python, TypeScript, Go, Bash, and SQL.

- **[Apache APISIX (`apache/apisix`)](https://github.com/apache/apisix)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/apisix?style=social&color=white)](https://github.com/apache/apisix/stargazers)  
  Dynamic, real-time, high-performance Apache open-source API gateway featuring hot-reloading routes, gRPC transcoding, and multi-protocol orchestration.

- **[Trigger.dev (`triggerdotdev/trigger.dev`)](https://github.com/triggerdotdev/trigger.dev)** [![GitHub_Stars](https://img.shields.io/github/stars/triggerdotdev/trigger.dev?style=social&color=white)](https://github.com/triggerdotdev/trigger.dev/stargazers)  
  Open-source background jobs and durable workflow orchestration platform for TypeScript/JavaScript with zero-timeout execution and automatic retries.

- **[Apache DolphinScheduler (`apache/dolphinscheduler`)](https://github.com/apache/dolphinscheduler)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/dolphinscheduler?style=social&color=white)](https://github.com/apache/dolphinscheduler/stargazers)  
  Distributed, extensible visual DAG workflow orchestration platform designed for high-reliability enterprise data and service pipelines.

- **[Activiti (`Activiti/Activiti`)](https://github.com/Activiti/Activiti)** [![GitHub_Stars](https://img.shields.io/github/stars/Activiti/Activiti?style=social&color=white)](https://github.com/Activiti/Activiti/stargazers)  
  Open-source lightweight workflow and Business Process Management (BPM) platform designed for cloud-native Spring Boot and Kubernetes deployments.

- **[Flowable (`flowable/flowable-engine`)](https://github.com/flowable/flowable-engine)** [![GitHub_Stars](https://img.shields.io/github/stars/flowable/flowable-engine?style=social&color=white)](https://github.com/flowable/flowable-engine/stargazers)  
  Apache-2.0 compact and high-performance Java business process engine supporting BPMN 2.0, CMMN case management, and DMN decision tables.

- **[Uber Cadence (`cadence-workflow/cadence`)](https://github.com/cadence-workflow/cadence)** [![GitHub_Stars](https://img.shields.io/github/stars/cadence-workflow/cadence?style=social&color=white)](https://github.com/cadence-workflow/cadence/stargazers)  
  MIT-licensed distributed, scalable, durable workflow orchestration engine created at Uber for fault-tolerant asynchronous business logic.

- **[Benthos / Redpanda Connect (`redpanda-data/connect`)](https://github.com/redpanda-data/connect)** [![GitHub_Stars](https://img.shields.io/github/stars/redpanda-data/connect?style=social&color=white)](https://github.com/redpanda-data/connect/stargazers)  
  Declarative, stateless stream processor and connector bridge mediating between 200+ protocols.

- **[Hatchet (`hatchet-dev/hatchet`)](https://github.com/hatchet-dev/hatchet)** [![GitHub_Stars](https://img.shields.io/github/stars/hatchet-dev/hatchet?style=social&color=white)](https://github.com/hatchet-dev/hatchet/stargazers)  
  MIT-licensed distributed, fault-tolerant task queue and DAG workflow orchestrator backed by PostgreSQL with built-in concurrency, rate limiting, and retries.

- **[Apache Camel (`apache/camel`)](https://github.com/apache/camel)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/camel?style=social&color=white)](https://github.com/apache/camel/stargazers)  
  Industry-standard open-source integration framework implementing all Enterprise Integration Patterns (EIP) with 300+ components and connectors for Spring Boot, Quarkus, and Kafka.

- **[Inngest (`inngest/inngest`)](https://github.com/inngest/inngest)** [![GitHub_Stars](https://img.shields.io/github/stars/inngest/inngest?style=social&color=white)](https://github.com/inngest/inngest/stargazers)  
  Event-driven durable execution engine and queue enabling developers to build reliable multi-step workflows and AI agents without managing infrastructure.

- **[Restate (`restatedev/restate`)](https://github.com/restatedev/restate)** [![GitHub_Stars](https://img.shields.io/github/stars/restatedev/restate?style=social&color=white)](https://github.com/restatedev/restate/stargazers)  
  Open-source Rust distributed durable execution runtime turning standard HTTP/gRPC handlers into resilient, exactly-once stateful workflows and virtual objects.

- **[Zeebe / Camunda (`camunda/camunda`)](https://github.com/camunda/camunda)** [![GitHub_Stars](https://img.shields.io/github/stars/camunda/camunda?style=social&color=white)](https://github.com/camunda/camunda/stargazers)  
  Source-available/open-source horizontally scalable BPMN 2.0 workflow and DMN decision engine engineered for cloud-native microservice orchestration.

- **[KrakenD (`krakend/krakend-ce`)](https://github.com/krakend/krakend-ce)** [![GitHub_Stars](https://img.shields.io/github/stars/krakend/krakend-ce?style=social&color=white)](https://github.com/krakend/krakend-ce/stargazers)  
  Ultra-fast stateless Go API Gateway specializing in Backend-for-Frontend (BFF) response aggregation.

- **[Spring Integration (`spring-projects/spring-integration`)](https://github.com/spring-projects/spring-integration)** [![GitHub_Stars](https://img.shields.io/github/stars/spring-projects/spring-integration?style=social&color=white)](https://github.com/spring-projects/spring-integration/stargazers)  
  Open-source extension of the Spring programming model providing lightweight messaging, channels, routers, transformers, and adapters inside Java applications.

- **[Apache ServiceMix & Karaf (`apache/karaf`)](https://github.com/apache/karaf)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/karaf?style=social&color=white)](https://github.com/apache/karaf/stargazers)  
  Modular OSGi runtime containers powering classic enterprise ESB deployments.

- **[Apache Camel Karavan (`apache/camel-karavan`)](https://github.com/apache/camel-karavan)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/camel-karavan?style=social&color=white)](https://github.com/apache/camel-karavan/stargazers)  
  Visual low-code integration designer and runtime built on Apache Camel enabling drag-and-drop EIP service orchestration directly on Kubernetes and Docker.

- **[LittleHorse (`littlehorse-enterprises/littlehorse`)](https://github.com/littlehorse-enterprises/littlehorse)** [![GitHub_Stars](https://img.shields.io/github/stars/littlehorse-enterprises/littlehorse?style=social&color=white)](https://github.com/littlehorse-enterprises/littlehorse/stargazers)  
  Kafka-backed microservice orchestration engine with native Java, Go, Python, and C# SDKs.

- **[WSO2 Micro Integrator (`wso2/micro-integrator`)](https://github.com/wso2/micro-integrator)** [![GitHub_Stars](https://img.shields.io/github/stars/wso2/micro-integrator?style=social&color=white)](https://github.com/wso2/micro-integrator/stargazers)  
  Apache-2.0 cloud-native ESB and integration runtime featuring a VS Code visual flow designer, protocol mediation, and prebuilt enterprise connectors.

**Frameworks for building custom systems**: Combine **Apache Camel + Karavan** (for EIP protocol mediation) with **Temporal / Conductor / Flowable** (for stateful Sagas & BPMN), **Dapr + NATS / Kafka** (for event-driven messaging), and **Kong / Apache APISIX** for a complete, vendor-independent middleware and service orchestration stack.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

⭐ Star the repo if you find it useful!

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Middleware-Service-Orchestration&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Middleware-Service-Orchestration&type=date&legend=top-left)

---

## ☕ Support

Thank you for visiting **Awesome-Middleware-Service-Orchestration**! 🙏  
If you find this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your engineering team and community

You can also support ongoing maintenance and curation by buying me a coffee:  
[![GitHub Sponsors](https://img.shields.io/badge/Sponsor-ishandutta2007-ea4aaa?style=for-the-badge&logo=github)](https://github.com/sponsors/ishandutta2007)

---

## ⚠️ Disclaimer

This list is for informational purposes only. Pricing, free tier limits, company valuations, and project metrics are subject to change—always verify directly with the respective vendor or repository.
