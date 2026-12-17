<p align="center">
  <img src="./assets/banner.svg" alt="Awesome Developer API Platform — Curated SaaS & Open-Source API Ecosystem Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Developer-API-Platform/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Developer API Platform

> **Curated List of Top SaaS/Commercial API Platforms & Open-Source GitHub Projects**  
> *Focused on API Gateways, Developer Portals, API Clients & Testing, OpenAPI/AsyncAPI/GraphQL Documentation, Mocking & API Observability*  
> **Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source GitHub projects** for **Developer API Platforms**. These tools streamline the entire API lifecycle—covering API design and OpenAPI/AsyncAPI specification authoring, Git-friendly local API clients, automated contract testing, high-throughput API gateways, self-service developer portals, interactive documentation, and real-time API telemetry across REST, GraphQL, gRPC, and event-driven architectures.

**Open-source emphasis**: Heavily expanded with major active projects for self-hosting, local-first offline API clients, cloud-native API gateways, interactive OpenAPI documentation renderers, API mocking servers, and internal developer portals—ideal for API architects, backend developers, platform engineers, and DevRel teams.

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **Developer API Platform & API Management market** is estimated at **$8.6 billion to $10.3 billion in 2026** (growing at ~16%–25% CAGR), driven by microservices, cloud-native architectures, and AI agent / MCP traffic. The sector is **moderately concentrated at the top**—where hyperscalers and enterprise leaders (Google Cloud Apigee, AWS, Microsoft, Datadog, Cisco/Splunk) capture large enterprise contracts—while remaining **highly fragmented at the developer-first, open-source, and AI-gateway layers**, where specialized tools compete fiercely on developer experience and self-hostability.

---

## ☁️ SaaS / Hosted Platforms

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

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub_Stars (descending).

- **[Hoppscotch](https://github.com/hoppscotch/hoppscotch)** [![GitHub_Stars](https://img.shields.io/github/stars/hoppscotch/hoppscotch?style=social&color=white)](https://github.com/hoppscotch/hoppscotch/stargazers)  
  Lightweight, ultra-fast open-source API development ecosystem offering a sleek web and desktop interface for testing REST, GraphQL, WebSocket, SSE, and MQTT endpoints.

- **[Docusaurus](https://github.com/facebook/docusaurus)** [![GitHub_Stars](https://img.shields.io/github/stars/facebook/docusaurus?style=social&color=white)](https://github.com/facebook/docusaurus/stargazers)  
  Modern open-source static site generator frequently paired with `docusaurus-plugin-openapi-docs` to build comprehensive, versioned developer portals and API hubs.

- **[Traefik](https://github.com/traefik/traefik)** [![GitHub_Stars](https://img.shields.io/github/stars/traefik/traefik?style=social&color=white)](https://github.com/traefik/traefik/stargazers)  
  Cloud-native application proxy and API gateway that automatically discovers services, routes HTTP/TCP/gRPC traffic, and manages Let's Encrypt TLS certificates dynamically.

- **[Bruno](https://github.com/usebruno/bruno)** [![GitHub_Stars](https://img.shields.io/github/stars/usebruno/bruno?style=social&color=white)](https://github.com/usebruno/bruno/stargazers)  
  Fast, Git-friendly, offline-first open-source API client storing API collections directly in plain-text `.bru` files on your filesystem—eliminating cloud sync lock-in.

- **[Kong Gateway (OSS)](https://github.com/Kong/kong)** [![GitHub_Stars](https://img.shields.io/github/stars/Kong/kong?style=social&color=white)](https://github.com/Kong/kong/stargazers)  
  Cloud-native, high-performance open-source API gateway built on NGINX and LuaJIT featuring a rich plugin ecosystem for rate limiting, authentication, transformations, and observability.

- **[Insomnia](https://github.com/Kong/insomnia)** [![GitHub_Stars](https://img.shields.io/github/stars/Kong/insomnia?style=social&color=white)](https://github.com/Kong/insomnia/stargazers)  
  Popular cross-platform open-source API design and debugging client supporting REST, GraphQL, gRPC, OpenAPI linting, and Git-based local collaboration.

- **[Backstage (Spotify)](https://github.com/backstage/backstage)** [![GitHub_Stars](https://img.shields.io/github/stars/backstage/backstage?style=social&color=white)](https://github.com/backstage/backstage/stargazers)  
  CNCF open-source framework for building internal developer portals featuring built-in API catalog plugins for discovering, documenting, and governing REST, GraphQL, and gRPC APIs.

- **[Grafana k6](https://github.com/grafana/k6)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/k6?style=social&color=white)](https://github.com/grafana/k6/stargazers)  
  Modern open-source load and performance testing tool using JavaScript to benchmark API throughput, latency percentiles, and SLOs.

- **[Hasura GraphQL Engine](https://github.com/hasura/graphql-engine)** [![GitHub_Stars](https://img.shields.io/github/stars/hasura/graphql-engine?style=social&color=white)](https://github.com/hasura/graphql-engine/stargazers)  
  High-performance open-source engine that instantly generates real-time GraphQL and REST APIs with fine-grained RBAC over existing databases.

- **[Envoy Proxy](https://github.com/envoyproxy/envoy)** [![GitHub_Stars](https://img.shields.io/github/stars/envoyproxy/envoy?style=social&color=white)](https://github.com/envoyproxy/envoy/stargazers)  
  High-performance C++ distributed edge and service proxy powering modern cloud-native API gateways, service meshes, and gRPC load balancing.

- **[Swagger UI](https://github.com/swagger-api/swagger-ui)** [![GitHub_Stars](https://img.shields.io/github/stars/swagger-api/swagger-ui?style=social&color=white)](https://github.com/swagger-api/swagger-ui/stargazers)  
  Industry-standard open-source tool for visualizing and interacting with OpenAPI 3.x and Swagger specifications directly in any browser.

- **[Redoc](https://github.com/Redocly/redoc)** [![GitHub_Stars](https://img.shields.io/github/stars/Redocly/redoc?style=social&color=white)](https://github.com/Redocly/redoc/stargazers)  
  Clean, responsive, three-panel open-source OpenAPI reference documentation generator widely used to publish fast, searchable static API docs.

- **[Yaak](https://github.com/mountain-loop/yaak)** [![GitHub_Stars](https://img.shields.io/github/stars/mountain-loop/yaak?style=social&color=white)](https://github.com/mountain-loop/yaak/stargazers)  
  Fast, local-first, offline desktop API client built with Rust and Tauri supporting REST, GraphQL, Server-Sent Events (SSE), and gRPC.

- **[Hurl](https://github.com/Orange-OpenSource/hurl)** [![GitHub_Stars](https://img.shields.io/github/stars/Orange-OpenSource/hurl?style=social&color=white)](https://github.com/Orange-OpenSource/hurl/stargazers)  
  Lightning-fast command-line tool written in Rust and powered by libcurl for running and chaining HTTP requests and declarative API assertions defined in plain text.

- **[Apache APISIX](https://github.com/apache/apisix)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/apisix?style=social&color=white)](https://github.com/apache/apisix/stargazers)  
  Dynamic, real-time, high-performance open-source API gateway built on NGINX and etcd offering hot-reloading plugins, multi-protocol support (HTTP, gRPC, Dubbo, MQTT), and OpenTelemetry integration.

- **[Scalar](https://github.com/scalar/scalar)** [![GitHub_Stars](https://img.shields.io/github/stars/scalar/scalar?style=social&color=white)](https://github.com/scalar/scalar/stargazers)  
  Modern, open-source interactive API documentation renderer and REST API client built from OpenAPI/Swagger specifications with built-in code snippets and dark-mode UI.

- **[Tyk Gateway (Open Source)](https://github.com/TykTechnologies/tyk)** [![GitHub_Stars](https://img.shields.io/github/stars/TykTechnologies/tyk?style=social&color=white)](https://github.com/TykTechnologies/tyk/stargazers)  
  Lightweight, high-throughput open-source API gateway written in Go supporting REST, GraphQL federation, gRPC, OAuth 2.0/OIDC, rate limiting, and developer portal integration.

- **[Mockoon](https://github.com/mockoon/mockoon)** [![GitHub_Stars](https://img.shields.io/github/stars/mockoon/mockoon?style=social&color=white)](https://github.com/mockoon/mockoon/stargazers)  
  Easiest-to-use open-source cross-platform desktop and CLI API mocking application enabling developers to spin up realistic REST/CRUD mock servers in seconds without remote deployment.

- **[WireMock](https://github.com/wiremock/wiremock)** [![GitHub_Stars](https://img.shields.io/github/stars/wiremock/wiremock?style=social&color=white)](https://github.com/wiremock/wiremock/stargazers)  
  Flexible, battle-tested open-source API mocking and service virtualization tool supporting stateful behavior, fault injection, request matching, and record-and-playback.

- **[Prism (Stoplight)](https://github.com/stoplightio/prism)** [![GitHub_Stars](https://img.shields.io/github/stars/stoplightio/prism?style=social&color=white)](https://github.com/stoplightio/prism/stargazers)  
  Open-source HTTP mock and contract-testing proxy server that generates realistic dynamic responses directly from OpenAPI v2/v3 specifications.

- **[GraphQL Mesh (The Guild)](https://github.com/ardatan/graphql-mesh)** [![GitHub_Stars](https://img.shields.io/github/stars/ardatan/graphql-mesh?style=social&color=white)](https://github.com/ardatan/graphql-mesh/stargazers)  
  Open-source API federation gateway allowing developers to query REST, OpenAPI, gRPC, SOAP, and SQL sources as a unified GraphQL API.

- **[Spectral (Stoplight)](https://github.com/stoplightio/spectral)** [![GitHub_Stars](https://img.shields.io/github/stars/stoplightio/spectral?style=social&color=white)](https://github.com/stoplightio/spectral/stargazers)  
  Flexible open-source JSON/YAML linter with out-of-the-box rulesets for enforcing OpenAPI, AsyncAPI, and organizational API style guides in CI/CD.

- **[KrakenD](https://github.com/krakend/krakend-ce)** [![GitHub_Stars](https://img.shields.io/github/stars/krakend/krakend-ce?style=social&color=white)](https://github.com/krakend/krakend-ce/stargazers)  
  Stateless, ultra-high-performance open-source API gateway and Backend-for-Frontend (BFF) aggregator written in Go that merges, filters, and transforms multiple microservices into a single endpoint.

- **[Step CI](https://github.com/stepci/stepci)** [![GitHub_Stars](https://img.shields.io/github/stars/stepci/stepci?style=social&color=white)](https://github.com/stepci/stepci/stargazers)  
  Open-source API testing and quality assurance framework supporting REST, GraphQL, gRPC, and OpenAPI contract validation in CI/CD pipelines using YAML/JSON workflows.

- **[Restish](https://github.com/danielgtaylor/restish)** [![GitHub_Stars](https://img.shields.io/github/stars/danielgtaylor/restish?style=social&color=white)](https://github.com/danielgtaylor/restish/stargazers)  
  Auto-discovering CLI client for interacting with RESTful APIs using OpenAPI specifications, built-in OAuth2 flows, and JMESPath filtering.

- **[Gravitee API Management](https://github.com/gravitee-io/gravitee-api-management)** [![GitHub_Stars](https://img.shields.io/github/stars/gravitee-io/gravitee-api-management?style=social&color=white)](https://github.com/gravitee-io/gravitee-api-management/stargazers)  
  Flexible, event-native open-source API management platform combining an API gateway, design studio, developer portal, and async API broker support (Kafka, MQTT, WebSockets).

- **[AsyncAPI Studio](https://github.com/asyncapi/studio)** [![GitHub_Stars](https://img.shields.io/github/stars/asyncapi/studio?style=social&color=white)](https://github.com/asyncapi/studio/stargazers)  
  Open-source specification and tooling ecosystem for designing, validating, and generating interactive documentation and code for event-driven APIs (Kafka, AMQP, WebSockets).

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Developer-API-Platform&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Developer-API-Platform&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Developer API Platform**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your team and developer community

You can also support ongoing maintenance and curation by buying me a coffee via the **[GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)** ☕.
