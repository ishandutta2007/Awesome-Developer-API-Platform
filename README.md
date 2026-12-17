# Awesome-Developer-API-Platform

## Top Developer API Platform Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on API Gateways, Developer Portals, API Clients & Testing, OpenAPI/GraphQL Documentation, Mocking & API Observability*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Developer API Platforms**. These tools streamline the entire API lifecycle—covering API design and OpenAPI/AsyncAPI specification authoring, Git-friendly local API clients, automated contract testing, high-throughput API gateways, self-service developer portals, interactive documentation, and real-time API telemetry across REST, GraphQL, gRPC, and event-driven architectures.



**Examples** include Dynatrace REST API, Datadog API, New Relic NerdGraph, Grafana API, Splunk REST API, Postman, Kong Konnect, Apigee, SwaggerHub, and ReadMe (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, local-first offline API clients, cloud-native API gateways, interactive OpenAPI documentation renderers, API mocking servers, and developer portals — ideal for API architects, backend developers, platform engineers, and DevRel teams.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Starting Pricing | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Google Cloud Apigee](https://google.com)** | Enterprise API management platform offering advanced traffic management, OAuth/JWT security policies, monetization, API analytics, and integrated developer portals. | Pay-as-you-go from ~$365/month per Base environment + ~$20 per million standard proxy calls (Standard subscription from ~$2,500/month) | 60-day free Evaluation trial (non-production only; auto-deleted after 60 days) | Parent Alphabet >$2T market cap (Google Cloud multi-billion-dollar revenue) |
| **[Datadog API](https://datadoghq.com)** | Full-featured REST API platform for submitting metrics, logs, and traces, managing dashboards and monitors as code, and inspecting API endpoint performance and security posture. | Pro Infrastructure Monitoring starts at $15/host/month (billed annually); APM starts at $31–$36+/host/month | Forever free tier: up to 5 hosts, 1-day metric retention (excludes APM, Logs, RUM, Synthetics) | ~$60B–$68B market cap (~$4.28B TTM revenue) |
| **[Splunk REST API](https://splunk.com)** | Enterprise programmatic interface for executing SPL searches, managing data inputs, orchestrating SOAR playbooks, and integrating security and operational telemetry into developer pipelines. | Workload-based or Ingest-based (~$1,800–$2,500+/GB/day annually) | 14-day Splunk Cloud free trial (up to 5 GB/day ingest, no credit card); 60-day self-hosted trial (reverts to 500 MB/day free license) | Acquired by Cisco for ~$28B (~$4B+ ARR) |
| **[Dynatrace REST API & Platform](https://dynatrace.com)** | Comprehensive observability and automation API platform enabling developers to programmatically query topology, ingest OpenTelemetry metrics, configure synthetic monitors, and automate incident workflows. | Foundation & Discovery starts at ~$0.01/host-hour (~$7/month/host); Infrastructure ~$0.04/host-hour (~$29/month/host); Full-Stack ~$0.01/GiB-hour (~$58/month/8 GiB host) | 15-day free trial of full platform (single SaaS tenant, no credit card; no permanent free tier) | ~$13B–$14.5B market cap (~$2.2B annual revenue) |
| **[Grafana Cloud HTTP API](https://grafana.com)** | Extensible REST API for provisioning dashboards, managing data sources, configuring alert rules, and automating multi-tenant observability workflows across Grafana Cloud. | Pro tier starts at $19/month platform fee + pay-as-you-go usage | Forever free tier: 10,000 active metric series (14-day retention), 50 GB each logs/traces/profiles/month, 3 active users, 500 k6 VUh/month | $9B valuation ($600M+ ARR) |
| **[New Relic NerdGraph (GraphQL API)](https://newrelic.com)** | Unified GraphQL API platform allowing engineering teams to query NRDB telemetry, configure alert policies, manage workloads, and automate observability across distributed systems. | Standard tier: $0.40/GB beyond free 100 GB + $10 for first paid full user (then ~$99/user/month, max 5 full users) | Forever free tier: 100 GB/month data ingest, 1 Full Platform user, unlimited Basic users, 500 synthetic checks/month, 8-day retention | $6.5B acquisition valuation (~$970M–$1B annual revenue) |
| **[Postman](https://postman.com)** | Collaborative cloud API platform providing API design, automated collection testing, mock servers, environment variables, and team workspaces across REST, GraphQL, gRPC, and WebSockets. | Solo tier starts at ~$9/user/month; Team tier starts at ~$19/user/month (billed annually) | Forever free tier: 1 user only (no team workspaces/collaboration), 100 AI credits/month, 5 integrations, 10,000 Postman API calls/month | $5.6B valuation (~$150M–$310M+ est. annual revenue) |
| **[Kong Konnect](https://konghq.com)** | Cloud-native API lifecycle and connectivity platform uniting managed API gateways, service mesh, API analytics, and customizable developer portals across multi-cloud environments. | Konnect Plus starts at ~$25/month (Serverless) or ~$200/month (Hybrid) + $200 per additional 1M requests | 30-day free trial of Konnect Plus (full enterprise features); Kong Gateway OSS is permanently free to self-host | $2B valuation ($100M+ ARR) |
| **[SwaggerHub (SmartBear)](https://swagger.io)** | Collaborative cloud platform for designing, standardizing, mocking, and documenting APIs using OpenAPI and AsyncAPI specifications with automated style-guide governance. | Team tier starts at ~$22–$30/user/month | Forever free individual tier: up to 10 active APIs and 5 component domains | Private (Vista Equity / Francisco Partners); hundreds of millions est. annual revenue |
| **[ReadMe](https://readme.com)** | Interactive developer hub and API documentation platform featuring live API explorers, personalized API key injection, changelogs, and real-time API usage metrics. | Pro tier starts at $250/month (billed annually) | Forever free Starter tier: 1 project, 1 admin/seat, 1 published version, 7-day analytics retention | ~$36M est. valuation (~$8M–$11M est. ARR) |



## Open-Source GitHub Projects



- **[Bruno](https://github.com)**  

  Fast, Git-friendly, offline-first open-source API client storing API collections directly in plain-text `.bru` files on your filesystem—eliminating cloud sync lock-in.



- **[Hoppscotch](https://github.com)**  

  Lightweight, ultra-fast open-source API development ecosystem offering a sleek web and desktop interface for testing REST, GraphQL, WebSocket, SSE, and MQTT endpoints.



- **[Insomnia (Open-Source Core)](https://github.com)**  

  Popular cross-platform open-source API design and debugging client supporting REST, GraphQL, gRPC, OpenAPI linting, and Git-based local collaboration.



- **[Kong Gateway (OSS)](https://github.com)**  

  Cloud-native, high-performance open-source API gateway built on NGINX and LuaJIT featuring a rich plugin ecosystem for rate limiting, authentication, transformations, and observability.



- **[Apache APISIX](https://github.com)**  

  Dynamic, real-time, high-performance open-source API gateway built on NGINX and etcd offering hot-reloading plugins, multi-protocol support (HTTP, gRPC, Dubbo, MQTT), and OpenTelemetry integration.



- **[Tyk Gateway (Open Source)](https://github.com)**  

  Lightweight, high-throughput open-source API gateway written in Go supporting REST, GraphQL federation, gRPC, OAuth 2.0/OIDC, rate limiting, and developer portal integration.



- **[Gravitee API Management](https://github.com)**  

  Flexible, event-native open-source API management platform combining an API gateway, design studio, developer portal, and async API broker support (Kafka, MQTT, WebSockets).



- **[KrakenD](https://github.com)**  

  Stateless, ultra-high-performance open-source API gateway and Backend-for-Frontend (BFF) aggregator written in Go that merges, filters, and transforms multiple microservices into a single endpoint.



- **[Scalar](https://github.com)**  

  Modern, open-source interactive API documentation renderer and REST API client built from OpenAPI/Swagger specifications with built-in code snippets and dark-mode UI.



- **[Swagger UI & Swagger Editor](https://github.com)**  

  Industry-standard open-source tools for visualizing, interacting with, and authoring OpenAPI 3.x and AsyncAPI specifications directly in any browser.



- **[Redoc](https://github.com)**  

  Clean, responsive, three-panel open-source OpenAPI reference documentation generator widely used to publish fast, searchable static API docs.



- **[Backstage (Spotify)](https://github.com)**  

  CNCF open-source framework for building internal developer portals featuring built-in API catalog plugins for discovering, documenting, and governing REST, GraphQL, and gRPC APIs.



- **[Prism (Stoplight)](https://github.com)**  

  Open-source HTTP mock and contract-testing proxy server that generates realistic dynamic responses directly from OpenAPI v2/v3 specifications.



- **[WireMock](https://github.com)**  

  Flexible, battle-tested open-source API mocking and service virtualization tool supporting stateful behavior, fault injection, request matching, and record-and-playback.



- **[Mockoon](https://github.com)**  

  Easiest-to-use open-source cross-platform desktop and CLI API mocking application enabling developers to spin up realistic REST/CRUD mock servers in seconds without remote deployment.



- **[Hurl](https://github.com)**  

  Lightning-fast command-line tool written in Rust and powered by libcurl for running and chaining HTTP requests and declarative API assertions defined in plain text.



- **[Step CI](https://github.com)**  

  Open-source API testing and quality assurance framework supporting REST, GraphQL, gRPC, and OpenAPI contract validation in CI/CD pipelines using YAML/JSON workflows.



- **[Spectral (Stoplight)](https://github.com)**  

  Flexible open-source JSON/YAML linter with out-of-the-box rulesets for enforcing OpenAPI, AsyncAPI, and organizational API style guides in CI/CD.



- **[Docusaurus (with OpenAPI Plugins)](https://github.com)**  

  Modern open-source static site generator frequently paired with `docusaurus-plugin-openapi-docs` to build comprehensive, versioned developer portals and API hubs.



- **[AsyncAPI Studio & Generator](https://github.com)**  

  Open-source specification and tooling ecosystem for designing, validating, and generating interactive documentation and code for event-driven APIs (Kafka, AMQP, WebSockets).



### Additional Strong Open-Source Options



- **[Restish](https://github.com)** — Auto-discovering CLI client for interacting with RESTful APIs using OpenAPI specifications, built-in OAuth2 flows, and JMESPath filtering.

- **[Yaak](https://github.com)** — Fast, local-first, offline desktop API client built with Rust and Tauri supporting REST, GraphQL, Server-Sent Events (SSE), and gRPC.

- **[Hasura GraphQL Engine](https://github.com)** — High-performance open-source engine that instantly generates real-time GraphQL and REST APIs with fine-grained RBAC over existing databases.

- **[GraphQL Mesh (The Guild)](https://github.com)** — Open-source API federation gateway allowing developers to query REST, OpenAPI, gRPC, SOAP, and SQL sources as a unified GraphQL API.

- **[k6 (Grafana k6)](https://github.com)** — Modern open-source load and performance testing tool using JavaScript to benchmark API throughput, latency percentiles, and SLOs.
