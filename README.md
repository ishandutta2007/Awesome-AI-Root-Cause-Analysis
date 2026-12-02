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

* [Datadog Watchdog (AI Root Cause Analysis)](https://datadoghq.com) - Always-on algorithmic observability engine that automatically detects anomalies, correlates faulty deployments/metrics/logs, and identifies root causes.
* [Dynatrace Davis AI](https://dynatrace.com) - Hypermodal AI engine combining causal, predictive, and generative AI with Smartscape topology to deliver deterministic root-cause analysis.
* [Moogsoft (Dell Technologies)](https://moogsoft.com) - Enterprise AI-driven observability and AIOps platform specializing in alert noise reduction, event correlation, and automated root-cause isolation.
* [BigPanda](https://bigpanda.io) - AI-powered IT operations and event correlation platform turning noisy infrastructure alerts into actionable incidents with probable root-cause insights.
* [New Relic AI](https://newrelic.com) - Full-stack observability AI assistant providing guided root-cause analysis, error explanations, and natural-language NRQL troubleshooting.
* [Shoreline.io (NVIDIA)](https://shoreline.io) - Incident automation and remediation platform enabling SREs to debug across fleets in real time and automate recurring root-cause fixes.
* [Resolve AI](https://resolve.ai) - Autonomous AI production engineer that investigates alerts, navigates codebases and live telemetry, and identifies root causes across cloud environments.
* [Traversal](https://traversal.com) - Autonomous AI SRE and root-cause investigation platform that correlates telemetry, deployments, and system topology to resolve complex production incidents.
* [Incident.io](https://incident.io) - Modern incident management platform featuring AI-assisted incident summaries, Slack/Teams workflows, and automated post-incident analysis.
* [Rootly](https://rootly.com) - AI-native incident management and on-call platform automating alert triage, Slack war rooms, root-cause timelines, and postmortems.
* [LogicMonitor Edwin AI](https://logicmonitor.com) - Enterprise AIOps agent that correlates alerts, predicts outages, and summarizes hybrid infrastructure root causes.
* [PagerDuty AIOps & Advance](https://pagerduty.com) - Event intelligence and generative AI incident response suite reducing alert noise and surfacing probable root causes and remediation steps.
* [Zebrium (ScienceLogic)](https://sciencelogic.com) - Machine-learning log analysis platform that automatically detects software incidents and surfaces root-cause log events without manual rules.
* [Causely](https://causely.ai) - Causal AI platform that continuously models application topology and cause-and-effect relationships to pinpoint real-time performance root causes.
