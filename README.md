# Awesome-AI-Root-Cause-Analysis

# Awesome AI Root Cause Analysis [![Awesome](https://awesome.re)](https://awesome.re)



Top AI Root Cause Analysis (Opensource) 🌟 Star if you like it! 🌟



A curated list of the best open-source AI root cause analysis (RCA) & AIOps software, autonomous SRE & incident investigation agents, alert correlation & noise reduction platforms, Kubernetes & cloud diagnostics tools, causal inference & anomaly detection libraries, log template mining engines, and commercial SaaS AI RCA platforms.



## Contents



- [Open-Source Software](#open-source-software)

  - [Autonomous AI Root-Cause Analysis (RCA) & SRE Investigation Agents](#autonomous-ai-root-cause-analysis-rca--sre-investigation-agents)

  - [AIOps Alert Correlation, Event Deduplication & Incident Management](#aiops-alert-correlation-event-deduplication--incident-management)

  - [Kubernetes & Cloud-Native Diagnostics & Auto-Remediation](#kubernetes--cloud-native-diagnostics--auto-remediation)

  - [Log Template Mining, Trace Analysis & Anomaly Detection Engines](#log-template-mining-trace-analysis--anomaly-detection-engines)

  - [Causal Inference & Dependency Graph Root-Cause Libraries](#causal-inference--dependency-graph-root-cause-libraries)

- [SaaS / Hosted Platforms](#saas--hosted-platforms)

- [Contributing](#contributing)

- [License](#license)



---



## Open-Source Software



### Autonomous AI Root-Cause Analysis (RCA) & SRE Investigation Agents



* [HolmesGPT (Robusta)](https://holmesgpt.dev) - Open-source AI agent for alert investigation and root-cause analysis that connects to Prometheus, Kubernetes, Loki, Tempo, and GitHub to diagnose incidents automatically. ([Source Code](https://github.com))

* [IncidentFox](https://github.com) - Open-source AI SRE agent designed to triage production alerts, correlate metrics/logs/deployments, identify root causes, and draft postmortems.

* [OpsMate](https://github.com) - Open-source SRE AI assistant and workflow engine empowering engineers to troubleshoot infrastructure, run diagnostics, and automate runbooks via natural language.

* [RCAgent](https://github.com) - Open-source tool-augmented LLM autonomous agent framework from Alibaba engineered for cloud root-cause analysis and log diagnostics.

* [OpenRCA / AIOpsLab (Microsoft)](https://github.com) - Open-source framework and benchmark suite by Microsoft for building, testing, and evaluating autonomous AIOps and root-cause analysis agents.



### AIOps Alert Correlation, Event Deduplication & Incident Management



* [Keep](https://keephq.dev) - Open-source AIOps and alert management platform featuring AI-driven alert correlation, deduplication, topology mapping, and automated incident workflows. ([Source Code](https://github.com))

* [Alertmanager (Prometheus)](https://prometheus.io) - Industry-standard open-source alert routing, grouping, inhibition, and deduplication engine for cloud-native observability stacks. ([Source Code](https://github.com))

* [Dispatch (Netflix)](https://github.com) - Open-source crisis and incident management orchestration framework integrating Slack, Jira, Google Docs, and Zoom for automated incident response.

* [OneUptime](https://oneuptime.com) - Complete open-source observability and incident management platform combining status pages, on-call rotation, alerting, logs, and traces. ([Source Code](https://github.com))

* [Grafana OnCall (OSS)](https://grafana.com) - Developer-friendly open-source incident response and on-call management tool with alert grouping and chatops workflows. ([Source Code](https://github.com))



### Kubernetes & Cloud-Native Diagnostics & Auto-Remediation



* [K8sGPT](https://k8sgpt.ai) - CNCF open-source tool for scanning Kubernetes clusters, diagnosing pod/node/network issues, and triaging root causes in plain English using local or cloud LLMs. ([Source Code](https://github.com))

* [Robusta](https://robusta.dev) - Open-source Kubernetes troubleshooting and automation platform that enriches Prometheus alerts with pod logs, events, and automated remediation playbooks. ([Source Code](https://github.com))

* [Botkube](https://botkube.io) - Open-source collaborative troubleshooting and monitoring assistant for Kubernetes integrated with Slack, Microsoft Teams, Discord, and AI diagnostics. ([Source Code](https://github.com))

* [kubectl-ai (Google Cloud Platform)](https://github.com) - Open-source AI-powered Kubernetes assistant translating natural-language debugging questions into `kubectl` diagnostics and manifest fixes.

* [Keptn](https://keptn.sh) - Cloud-native application lifecycle and SLO-driven orchestration toolkit that validates deployments and triggers automated remediation on performance regressions. ([Source Code](https://github.com))



### Log Template Mining, Trace Analysis & Anomaly Detection Engines



* [Drain3 (IBM)](https://github.com) - Open-source online log template mining and streaming log parser used in AIOps pipelines to cluster millions of raw logs into structured events.

* [LogAI (Salesforce)](https://github.com) - Open-source library for log analytics and intelligence supporting deep-learning log anomaly detection, clustering, and root-cause summarization.

* [Netdata](https://netdata.cloud) - Real-time, high-resolution infrastructure monitoring engine featuring built-in unsupervised machine learning anomaly detection across every collected metric. ([Source Code](https://github.com))

* [SigNoz](https://signoz.io) - Open-source APM, logs, and distributed tracing platform built on OpenTelemetry and ClickHouse for pinpointing latency bottlenecks across microservices. ([Source Code](https://github.com))

* [Jaeger](https://jaegertracing.io) - CNCF open-source distributed tracing platform for monitoring and troubleshooting complex microservice dependency paths and cascading failures. ([Source Code](https://github.com))



### Causal Inference & Dependency Graph Root-Cause Libraries



* [DoWhy & PyRCA (Microsoft / Salesforce)](https://github.com) - Open-source Python library dedicated to metric-based root cause analysis using causal discovery, Bayesian networks, and graph propagation.

* [CausalNex (QuantumBlack / McKinsey)](https://github.com) - Open-source Python library using Bayesian Networks to combine machine learning and domain expertise for causal reasoning and root-cause modeling.

* [PyOD (Python Outlier Detection)](https://readthedocs.io) - Comprehensive open-source Python toolkit featuring 45+ anomaly detection algorithms for identifying failing metrics and outlier services. ([Source Code](https://github.com))



---



## SaaS / Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| [Shoreline.io (NVIDIA)](https://shoreline.io) | Incident automation and remediation platform enabling SREs to debug across fleets in real time and automate recurring root-cause fixes. | Integrated into NVIDIA Mission Control / NVIDIA AI Enterprise (pay-as-you-go cloud GPU tiers) | 90-day free trial (NVIDIA AI Enterprise); no permanent free tier | Acquired by NVIDIA (~$100M acq; NVIDIA multi-trillion market cap) |
| [Moogsoft (Dell Technologies)](https://moogsoft.com) | Enterprise AI-driven observability and AIOps platform specializing in alert noise reduction, event correlation, and automated root-cause isolation. | ~$417–$833/month (Essentials base package) | Sales-gated PoC / demo only; no self-serve free tier or trial | Dell Technologies (~$195B market cap / ~$179B TTM revenue) |
| [Datadog Watchdog (AI Root Cause Analysis)](https://datadoghq.com) | Always-on algorithmic observability engine that automatically detects anomalies, correlates faulty deployments/metrics/logs, and identifies root causes. | $15/host/month (Infra Pro, annual); APM $31/host/month | Permanent Free tier (up to 5 hosts, 1-day metric retention); 14-day full platform trial | ~$4.3B TTM revenue ($3.43B FY25) |
| [Dynatrace Davis AI](https://dynatrace.com) | Hypermodal AI engine combining causal, predictive, and generative AI with Smartscape topology to deliver deterministic root-cause analysis. | $7/host/month (Foundation); $29/host/month (Infra); $58/8 GiB host/month (Full-Stack) | 15-day full platform free trial; no permanent free tier | ~$13.5B–$14B market cap / $2.02B FY26 revenue |
| [New Relic AI](https://newrelic.com) | Full-stack observability AI assistant providing guided root-cause analysis, error explanations, and natural-language NRQL troubleshooting. | $0.40/GB data ingest (beyond free limit) + $49/month Core user | Permanent Free tier: 100 GB/month data ingest, 1 full user, unlimited basic users, 500 synthetic checks/mo | $6.5B acquisition valuation / ~$1B revenue |
| [LogicMonitor Edwin AI](https://logicmonitor.com) | Enterprise AIOps agent that correlates alerts, predicts outages, and summarizes hybrid infrastructure root causes. | $16/Hybrid Unit/month (Essentials, annual); $53/Hybrid Unit/month (Signature + Edwin AI) | 14–15 day free trial; no permanent free tier | ~$2.4B valuation |
| [Resolve AI](https://resolve.ai) | Autonomous AI production engineer that investigates alerts, navigates codebases and live telemetry, and identifies root causes across cloud environments. | Enterprise contract (custom quote based on telemetry & scale) | Sales-gated pilot / demo only; no public self-serve free tier | $1.5B valuation ($190M+ raised) |
| [BigPanda](https://bigpanda.io) | AI-powered IT operations and event correlation platform turning noisy infrastructure alerts into actionable incidents with probable root-cause insights. | Starts at 20,000 Universal Credits (~$230K+/yr enterprise; legacy ~$6K/yr) | Sales-gated Proof of Value (POV) only; no self-serve free tier or trial | $1.2B valuation (~$67M–$80M+ est. ARR) |
| [PagerDuty AIOps & Advance](https://pagerduty.com) | Event intelligence and generative AI incident response suite reducing alert noise and surfacing probable root causes and remediation steps. | $21/user/month (Pro, annual); $2,800/year (Reliability Platform Starter w/ AIOps) | Permanent Free tier: up to 5 users, 1 schedule, 1 escalation policy, 100 SMS/phone/month | ~$1.1B–$1.2B market cap / $493M FY26 revenue |
| [Traversal](https://traversal.com) | Autonomous AI SRE and root-cause investigation platform that correlates telemetry, deployments, and system topology to resolve complex production incidents. | Enterprise contract (custom quote based on log volume & microservices) | Sales-gated pilot / demo only; no public self-serve free tier | $1B valuation ($173M raised) |
| [Zebrium (ScienceLogic)](https://sciencelogic.com) | Machine-learning log analysis platform that automatically detects software incidents and surfaces root-cause log events without manual rules. | ~$5/device/month (ScienceLogic Standard / Skylar One) | Sales-gated Test Drive / PoC only; no permanent free tier | ~$837M valuation / ~$100M ARR (ScienceLogic) |
| [Incident.io](https://incident.io) | Modern incident management platform featuring AI-assisted incident summaries, Slack/Teams workflows, and automated post-incident analysis. | $15/user/month (Team, annual) + $10–$12/user/month On-Call | Permanent Free tier: up to 5 users, 1 on-call schedule, 1 workflow, 1 status page | ~$250M–$400M valuation (~$10M–$20M est. ARR) |
| [Rootly](https://rootly.com) | AI-native incident management and on-call platform automating alert triage, Slack war rooms, root-cause timelines, and postmortems. | $20/user/month (Incident Response) + $20/user/month (On-Call) | 14-day free trial; $1/yr Startup plan (<25 employees); no permanent free tier | ~$48M valuation (~$4M–$8M est. ARR) |
| [Causely](https://causely.ai) | Causal AI platform that continuously models application topology and cause-and-effect relationships to pinpoint real-time performance root causes. | $2,000/month (Professional, up to 500 services) | 30-day self-serve free trial (up to 500 services); no permanent free tier | $11M+ raised (Seed) |
