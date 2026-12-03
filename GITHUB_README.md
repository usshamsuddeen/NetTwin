<div align="center">

# NetTwin 3.0 Enterprise

### Hybrid Real-Time Network Security Digital Twin & Closed-Loop Autonomous Response Platform

<br/>

[![Python 3.11+](https://img.shields.io/badge/python-3.11%20%7C%203.12%20%7C%203.13-0078D4.svg?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/downloads/)
[![FastAPI 0.115+](https://img.shields.io/badge/FastAPI-0.115+-009688.svg?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![AWS Architecture](https://img.shields.io/badge/AWS-Dual--Region%20IaC-FF9900.svg?style=for-the-badge&logo=amazon-web-services&logoColor=white)](infra/terraform/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

[![Tests: 163 Passed](https://img.shields.io/badge/tests-163%20passed%20·%2029%20modules-brightgreen.svg?style=flat-square)](tests/)
[![Conformal Coverage](https://img.shields.io/badge/Conformal%20Coverage-92.47%25%20(%E2%89%A590%25)-blueviolet.svg?style=flat-square)](eval/results/dataset_coverage.csv)
[![30 Benchmarks](https://img.shields.io/badge/Evaluated-30%20Datasets%20·%201998--2026-informational.svg?style=flat-square)](real_data/README.md)
[![Zero-Trust Ingestion](https://img.shields.io/badge/Ingestion-HMAC--SHA256%20·%20mTLS%20·%2030s%20Anti--Replay-blue.svg?style=flat-square)](nettwin/ingestion/authenticity.py)
[![ISO 23247](https://img.shields.io/badge/Architecture-ISO%2023247%20Aligned-success.svg?style=flat-square)](docs/ISO23247_MAPPING.md)

<br/>

**A full-stack cyber-physical network security digital twin combining discrete-time flow simulation, live physical/cloud telemetry synchronization, conformal anomaly calibration, topology-constrained causal root-cause analysis, Bayesian attack-graph risk scoring, sandbox-gated autonomous response, and sovereign SOC intelligence.**

<br/>

[Overview](#executive-overview) · [Architecture](#system-architecture) · [Core Subsystems](#core-subsystems) · [Benchmarks](#empirical-benchmarks--performance) · [AWS Deployment](#aws-multi-region-infrastructure) · [Getting Started](#getting-started) · [API Reference](#rest-api--websocket-specification) · [Integrations](#soc-telemetry--siem-integrations) · [Security](#security-governance--standards)

</div>

---

## Executive Overview

Enterprise networks span hybrid AWS VPCs, campus backbones, and edge/IoT segments, creating an operational gap between passive SIEM alert streams and offline network simulators that drift from production traffic.

**NetTwin 3.0** closes this loop by pairing an asynchronous discrete-time network simulator (`SimulationEngine`) with a bidirectional real-world synchronization layer (`SyncEngine`) that automatically transitions entities across a calibrated state machine (`SIMULATED` → `SHADOW` → `HYBRID`). The platform supports instant zero-downtime hot-swapping between a **35-node Enterprise Campus** topology and a **12-node, 5-tier AWS 3-Tier Enterprise Cloud** topology (`apps/aws-3tier/topology.json`).

When telemetry deviates, NetTwin detects anomalies with an ensemble of **24-hour seasonal EMA/MAD baselines**, a **pure-NumPy Isolation Forest**, and an **SVD/PCA Subspace SPE ($Q$-statistic)** detector, calibrates alert confidence and forecast bands using **Split Conformal Prediction** and **Adaptive Conformal Inference (ACI)**, isolates root causes via **topology-constrained Granger-style causal ranking**, evaluates candidate mitigations inside a **forked counterfactual twin sandbox**, and optionally enforces reversible remediations on AWS infrastructure (`EC2 Security Groups`, `VPC NACLs`, `SSM tc`, `WAFv2`) under strict safety guardrails and dry-run defaults.

### Capability Matrix

| Capability | Offline Simulators | Traditional SIEM / SOAR | **NetTwin 3.0** |
|:---|:---|:---|:---|
| **Live Telemetry Sync** | Synthetic traffic only | Log collection without twin model | Per-entity `SIMULATED ↔ SHADOW ↔ HYBRID` state machine |
| **Statistical Calibration** | Uncalibrated thresholds | Static heuristic rules | Split Conformal $p$-values + Gibbs & Candès online ACI ($1-\alpha \ge 90\%$) |
| **Drift Disambiguation** | None | Manual baseline tuning | Page-Hinkley drift vs. attack separation with continual retraining |
| **Root-Cause & Risk** | Manual trace review | Correlated log alerts | Topology-constrained lagged-correlation RCA + PageRank attack graph |
| **Safe Closed-Loop Response** | None | Unverified playbook triggers | Linear Thompson Sampling bandit vetted by 20-tick twin-fork sandbox |
| **Cloud Dataset Replay** | Local file downloads | Batch ETL storage | Zero-disk chunked S3 Open Data streamer (`botocore.UNSIGNED`, `$0.00`) |
| **Air-Gapped SOC Analyst** | None | Cloud-only LLM APIs | Local Ollama (`llama3.2`) → Bedrock Claude 3.5 → `RuleBasedAnalyst` |
| **Resilience Workbench** | Ad-hoc scripts | Static runbooks | Declarative Scenario Studio (`/studio/`) & What-If fork engine |

---

## System Architecture

```text
+----------------------------------------------------------------------------------------------------+
|                                    NETTWIN 3.0 SYSTEM ARCHITECTURE                                 |
+----------------------------------------------------------------------------------------------------+
|  PHYSICAL & CLOUD TELEMETRY PLANE                                                                  |
|  AWS VPC Flow Logs (/vpc/nettwin-flowlogs) · CloudWatch Metrics · CloudTrail · Traffic Mirroring   |
|  On-Premise Syslog (RFC 3164/5424 UDP 5514, RFC 5425 mTLS 6514) · SNMPv2c · AWS Open Data S3       |
+--------------------------------------------------+-------------------------------------------------+
                                                   | Authenticated Ingestion Pipe
                                                   v
+----------------------------------------------------------------------------------------------------+
|  INGESTION, AUTHENTICITY & HYBRID SYNCHRONIZATION (nettwin/ingestion/)                             |
|  - IngestAuthenticator: HMAC-SHA256 + 30s anti-replay cache + mTLS cert FP + forwarder allowlist   |
|  - Normalizer & syslog_parser: JSON / JSONL / RFC 3164 / RFC 5424 / VXLAN (UDP 4789)               |
|  - SyncEngine: [SIMULATED] ──(Live Feed)──> [SHADOW] ──(Fidelity >= Min)──> [HYBRID]               |
|  - Divergence: D = w_rel * rel_err + w_corr * (1 - r_Pearson)  |  Stale timeout: 8.0s              |
+--------------------------------------------------+-------------------------------------------------+
                                                   | Synchronized TelemetryTick Stream
                                                   v
+----------------------------------------------------------------------------------------------------+
|  TWIN STATE, DETECTION, CALIBRATION & DRIFT (nettwin/twin/)                                        |
|  - TwinState: rolling history buffers, per-node/link health scoring & KPI rollup                   |
|  - AnomalyDetector: 24h Seasonal EMA/MAD (freeze_z=8.0) + IsolationForest + 5-tick persistence     |
|  - SubspaceDetector: rolling log1p link throughput SVD (k=5) + SPE/Q-statistic residuals           |
|  - ConformalCalibrator: split-conformal p-values, empirical intervals & anomaly-frozen ACI         |
|  - DriftMonitor: Page-Hinkley tests disambiguating benign drift from active attacks                |
+--------------------------------------------------+-------------------------------------------------+
                                                   | Calibrated Signals, Forecasts & Alerts
                                                   v
+----------------------------------------------------------------------------------------------------+
|  CAUSAL RCA, FORECASTING, ATTACK GRAPH & SCENARIO FORKING (nettwin/twin/, risk/, scenario/)        |
|  - CausalAnalyzer: hop-constrained (d <= 3) lagged cross-correlation + onset precedence ranking    |
|  - Predictor: damped Holt linear filter (phi=0.9) with 95% link saturation early warnings          |
|  - AttackGraph: Personalized-PageRank compromise propagation & crown-jewel expected loss           |
|  - SimulationEngine.clone(): sub-second counterfactual forks for What-If & Scenario Studio drills    |
+--------------------------------------------------+-------------------------------------------------+
                                                   | Ranked Root Causes & Risk Context
                                                   v
+----------------------------------------------------------------------------------------------------+
|  CLOSED-LOOP RESPONSE & AWS ACTUATION (nettwin/response/, actuation/)                              |
|  - ResponseAgent: 8-dim LinearThompsonBandit (rate_limit, block_flow, reroute, isolate)            |
|  - Safety & Sandbox Gate: protected entity rules + 20-tick cloned twin health improvement gate     |
|  - AWSActuator: EC2 Quarantine SG, VPC NACL Deny, SSM tc qdisc, WAFv2 Rate-Limit + Rollback        |
+--------------------------------------------------+-------------------------------------------------+
                                                   | Real-Time Events & REST / WebSocket Hub
                                                   v
+----------------------------------------------------------------------------------------------------+
|  SOC INTELLIGENCE, INTERFACES & INTEGRATIONS (nettwin/llm/, api/, integrations/, dashboard/)       |
|  - SecurityAnalyst: Ollama (llama3.2) -> Bedrock (Claude 3.5) -> RuleBasedAnalyst + MITRE RAG      |
|  - Web UI: Windows 11 Fluent 2 Live Dashboard (/) + Scenario Studio Workbench (/studio/)           |
|  - Exporters: Prometheus (/api/prom) + Grafana + SIEM (CEF/LEEF) + HMAC Webhooks                   |
+----------------------------------------------------------------------------------------------------+
```

---

## Core Subsystems

### 1. Ingestion, Zero-Trust Auth & Cloud Adapters ([nettwin/ingestion/](nettwin/ingestion/))

* **Multi-Protocol Listeners ([`server.py`](nettwin/ingestion/server.py)):** Asynchronous UDP listener (`5514/udp`) for RFC 3164/5424 syslog and JSON-lines telemetry, plus an RFC 5425 TLS/mTLS TCP listener (`6514/tcp`) enforcing `ssl.CERT_REQUIRED` and SHA-256 client certificate fingerprint validation (`allowed_cert_fps`).
* **Zero-Trust HTTP Ingest ([`authenticity.py`](nettwin/ingestion/authenticity.py)):** Protects `POST /api/ingest/telemetry` via:
  * **HMAC-SHA256 payload signing:** Computes signatures over `"{timestamp}.{raw_body}"` (`X-NetTwin-Signature: sha256=...`, `X-Timestamp`).
  * **Anti-replay enforcement:** Enforces a 30-second clock-skew window (`skew_window_s = 30.0`) backed by a sliding replay-key cache.
  * **mTLS fingerprint & source IP controls:** Validates `X-Client-Cert-FP`, optional forwarder IP allowlisting (`enforce_ip_whitelist`), and `X-Internal-Token` for trusted internal streamers.
* **Canonical Normalization ([`normalize.py`](nettwin/ingestion/normalize.py), [`syslog_parser.py`](nettwin/ingestion/syslog_parser.py)):** Converts `gauge`/`snmp`, `interface`, and `flow`/`netflow` payloads (JSON, JSONL, RFC 3164, RFC 5424 key=value) into `NormalizedBatch` updates.
* **AWS & Network Adapters ([`adapters/`](nettwin/ingestion/adapters/)):**
  * [`AWSAdapter`](nettwin/ingestion/adapters/aws_adapter.py): Polls CloudWatch Logs (`/vpc/nettwin-flowlogs`, VPC Flow Log v2 14-field parser with delivery-delay instrumentation), CloudWatch EC2 metrics (`CPUUtilization`, `NetworkIn`/`Out`, `NetworkPacketsIn`/`Out`), and optional CloudTrail topology events.
  * [`TrafficMirrorAdapter`](nettwin/ingestion/adapters/traffic_mirror.py): Listens on VXLAN UDP port `4789`, strips 8-byte VXLAN encapsulation, and parses inner IPv4 TCP/UDP/ICMP flows via `dpkt` (with a built-in pure-Python fallback).
  * [`AWSDiscovery`](nettwin/ingestion/adapters/aws_discovery.py): Enumerates tagged EC2 instances, subnets, IGWs, security groups, and ENIs into `aws_sync_map.json`.
  * [`SNMPAdapter`](nettwin/ingestion/adapters/snmp_adapter.py): Polls 64-bit `IF-MIB` counters (`ifHCInOctets`, `ifHCOutOctets`, `ifHCInUcastPkts`, `ifHCOutUcastPkts`) when installed with `nettwin[snmp]`.
  * [`AWSCloudTrafficStreamer`](nettwin/ingestion/aws_streamer.py): Streams CSE-CIC-IDS2018 partitions directly from public AWS Open Data (`s3://cse-cic-ids2018/`) in memory via `botocore.UNSIGNED` (`0 MB` local disk usage, `$0.00` AWS transfer/access cost), alongside `CloudWatchLivePoller` for 5s/10s ALB and EC2 metric interpolation.

### 2. Hybrid Synchronization Engine ([`sync.py`](nettwin/ingestion/sync.py))

* **Automated State Machine (`SIMULATED` ↔ `SHADOW` ↔ `HYBRID`):** Entities start in `SIMULATED`, move to `SHADOW` upon receiving live telemetry, and promote to `HYBRID` (where live measurements drive the twin entity while simulated paths fill unobserved metrics) after `hybrid_after_ticks` (`8` default) consecutive high-fidelity ticks (`fidelity >= fidelity_hybrid_min`).
* **Scale- and Shape-Aware Divergence:** Evaluated across `throughput_mbps`, `pps`, and `latency_ms`:

  $$
  D = w_{\text{rel}} \cdot \min\!\left(1,\, \frac{|\mu_{\text{sim}} - \mu_{\text{real}}|}{\mu_{\text{sim}} + \mu_{\text{real}} + 10^{-3}}\right) + w_{\text{corr}} \cdot (1 - r_{\text{Pearson}}), \qquad \text{Fidelity} = 100 \cdot (1 - D)
  $$

  (Code defaults: $w_{\text{rel}} = 0.6$, $w_{\text{corr}} = 0.4$, `drop_after_ticks = 5`, `staleness_s = 8.0`.)
* **Stale Reversion & Drift Flags:** Entities silent for $> 8.0\text{s}$ revert cleanly to `SIMULATED`; entities trapped in `SHADOW` below `fidelity_warn` (`55.0`) for `drift_after_ticks` (`12`) raise `sync:divergence` alerts.

### 3. Detection, Subspace PCA, Conformal Calibration & Drift ([nettwin/twin/](nettwin/twin/))

* **Ensemble Anomaly Detector ([`detector.py`](nettwin/twin/detector.py)):**
  * `SeasonalBaseline` tracks 24 hour-of-day `RobustBaseline` EMA/MAD estimators with attack-protected baseline freezing (`freeze_z = 8.0`) and global consistency fallback across 6 node metrics (`throughput_mbps`, `pps`, `latency_ms`, `packet_loss_pct`, `fanout`, `bytes_ratio`) and 4 link metrics (`utilization_pct`, `throughput_mbps`, `latency_ms`, `packet_loss_pct`).
  * Pure-NumPy `IsolationForest` (`40` trees, `128` subsample size, retrained every `120` ticks on benign snapshots) scores multivariate feature vectors.
  * A `persistence_ticks = 5` streak gate suppresses isolated heavy-tailed bursts while preserving persistent attack detection.
* **SVD/PCA Subspace Detector ([`subspace.py`](nettwin/twin/subspace.py)):** Maintains a rolling `window = 180` matrix of $\log(1 + \text{throughput\_mbps})$ across all active links, computes SVD top-$k$ (`n_components = 5`) principal components, scores ticks via Squared Prediction Error ($\text{SPE} = \|\mathbf{r}\|_2^2$), tracks per-link residual attribution, and resets cleanly when topology schemas change.
* **Split Conformal Prediction & ACI ([`conformal.py`](nettwin/twin/conformal.py)):**
  * Computes finite-sample upper-tail $p$-values $p(x) = \frac{|\{s_i \ge x\}| + 1}{N + 1}$ and alert confidences $1 - p(x)$ over benign calibration scores (`calibration_size = 400`).
  * Constructs $(1 - \alpha_t)$ empirical forecast intervals ($\alpha = 0.10$, nominal coverage $\ge 90\%$) and runs Gibbs & Candès Adaptive Conformal Inference ($\alpha_{t+1} = \text{clip}(\alpha_t + \gamma(\alpha - \text{err}_t),\, 0.01,\, 0.5)$) with `aci_freeze_on_anomaly = True` so active attacks cannot corrupt threshold adaptation.
* **Page-Hinkley Drift Disambiguation ([`drift.py`](nettwin/twin/drift.py)):** Monitors `network_throughput` and `network_latency` (`delta = 0.02`, `lam = 30.0`, `cooldown_ticks = 100`). Benign shifts (`suspected_attack == False`) trigger continual retraining of detector and subspace models; concurrent attack spikes suppress retraining.
* **Alert Explainability ([`explain.py`](nettwin/twin/explain.py)):** Produces per-feature $z$-scores, leave-one-out occlusion deltas, and per-link PCA residual shares.

### 4. Causal RCA, Forecasting & Bayesian Attack Graph ([`causal.py`](nettwin/twin/causal.py), [`predictor.py`](nettwin/twin/predictor.py), [`attack_graph.py`](nettwin/risk/attack_graph.py))

* **Topology-Constrained Causal RCA (`CausalAnalyzer`):** Screens metric series within `WINDOW = 80` ticks and graph distance `MAX_DIST <= 3` hops using lagged cross-correlation (`max_lag = 3`), scoring candidate root causes by anomaly magnitude (`0.35`), downstream explained correlation (`0.30`), temporal onset precedence (`0.15`), topological degree centrality (`0.10`), focus proximity (`+0.25` / `+0.10`), and upstream penalty (`-0.35`).
* **Damped Holt Forecasting (`Predictor`):** Tracks per-entity `HoltFilter` (`phi = 0.9`, `alpha = 0.35`, `beta = 0.1`) and emits proactive saturation alerts when loaded links are projected to cross `95%` capacity.
* **Bayesian Attack Graph (`AttackGraph`):** Runs `25` Personalized-PageRank iterations (`damping = 0.85`) seeded by node vulnerability priors, exposure weights, and active alerts/attacks, computing per-node `compromise`, `expected_loss`, normalized `network_risk`, and greedy highest-probability paths to `db` crown jewels.

### 5. Counterfactual Sandbox, Autonomous Bandit & AWS Actuation ([nettwin/scenario/](nettwin/scenario/), [nettwin/response/](nettwin/response/), [nettwin/actuation/](nettwin/actuation/))

* **What-If & Scenario Studio ([`whatif.py`](nettwin/twin/whatif.py), [`scenario/engine.py`](nettwin/scenario/engine.py)):** Clones the live `SimulationEngine` (`snapshot()` / `restore()`) to evaluate `link_failure`, `node_failure`, `surge`, `attack`, or `config_change` injections in parallel against an untouched baseline fork and verifies declarative expectations (`health_min`, `health_drop_max`, `affected_count`, `saturation_count`, `alert_fired`, `recovery_ticks`).
* **Contextual Bandit Response ([`response/agent.py`](nettwin/response/agent.py)):** Uses a ridge-linear Thompson Sampling bandit (`LinearThompsonBandit`, 8-dim context vector, persisted to `bandit_state.json`) across `rate_limit`, `block_flow`, `reroute`, and `isolate`. Every candidate passes hard infrastructure protections (never isolates `core_router`, `internet_gateway`, `firewall`, or `distribution_switch`; only isolates `workstation`/`iot`) and a **20-tick counterfactual twin-fork pre-flight check** (`acted > base + min_improvement`) before execution in `approval` (default), `auto`, or `off` mode.
* **AWS Closed-Loop Actuation ([`actuation/`](nettwin/actuation/)):** `ActuationBridge` → `ActuationSafety` → `ResponseToAWS` → `AWSActuator` translates approved responses into:
  * `isolate`: Creates/applies a quarantine EC2 Security Group (`MODIFY_INSTANCE_SG`) with prior-SG rollback metadata.
  * `block_flow`: Inserts a VPC Network ACL ingress deny rule (`CREATE_NACL_ENTRY`).
  * `rate_limit`: Applies SSM `tc qdisc` token-bucket shaping (`SSM_SEND_COMMAND`) or AWS WAFv2 rate-based rules (`CREATE_WAF_RATE_RULE`).
  * Transitions through `PENDING → TRANSITIONING → ENFORCED` (polling EC2/NACL eventual consistency up to `30s`) with automatic `ROLLED_BACK` recovery on error or convergence timeout. Defaults to `enabled = False`, `dry_run = True`, protects `management_cidr`, and provides an instant runtime disable switch (`POST /api/actuation/disable`).

### 6. Sovereign AI Analyst & Fluent 2 Interfaces ([nettwin/llm/](nettwin/llm/), [dashboard/](dashboard/), [studio/](studio/))

* **Three-Tier Analyst (`SecurityAnalyst`):** `AutoProvider` prioritizes air-gapped local **Ollama** (`llama3.2` on `http://localhost:11434`, 30s TTL cached heartbeat), falls back to **Amazon Bedrock** (`anthropic.claude-3-5-sonnet-20240620-v1:0`), and guarantees 100% availability via the deterministic `RuleBasedAnalyst` engine — enriched by [`KnowledgeBase`](nettwin/llm/kb.py) hybrid dense-embedding (`nomic-embed-text` / Titan Embed v2) + TF-IDF MITRE ATT&CK retrieval (`27` built-in techniques or custom `data/attack_kb.json`).
* **Windows 11 Fluent 2 Dashboard (`/`):** Mica/Acrylic glassmorphism (`Segoe UI Variable`, `Cascadia Code`), 4-tab organization onboarding & 5-stage synthesis sequence, zero-downtime topology switcher (`aws-3tier` / `default`), VPC subnet enclosure overlays, live health gauge, AWS cloud KPIs (`ALB RATE`, `500 ERRORS`, `RDS CONNS`), tier health strip, entity/link inspector with explainability & causal chains, and 5 slide-over drawers (What-If, Real-World Sync, AWS Cloud Traffic Streamer, Autonomous Response, Security Analyst).
* **Scenario Studio (`/studio/`):** Interactive resilience drill builder with 4 quick-start presets, declarative injection/expectation rows, health trajectory canvas with 70% SLA reference line, and drill scorecard tracking.

---

## Empirical Benchmarks & Performance

### 1. 30-Dataset Longitudinal Evaluation (1998–2026)

Evaluated by [`eval/p2_detect.py`](eval/p2_detect.py) (`--all-datasets`, $\alpha = 0.10$, `calibration_size = 500`, ACI enabled) against the 30 intrusion detection benchmarks registered in [`real_data/manifest.json`](real_data/manifest.json) (recorded in [`eval/results/dataset_coverage.csv`](eval/results/dataset_coverage.csv)):

> **Dataset Storage Disclosure:** `real_data/` stages **9.33 GB** (`9,329.56 MB`, `4,336,194` rows) locally — combining complete corpora (such as `NSL-KDD`, `ISCX 2012` flows, `ADFA-LD`, and `CIC MalMem 2022`) with stratified evaluation partitions (`5k–330k` rows) — while full public archives (`142.48 GB` indexed / up to `~450 GB` raw PCAPs) are referenced in [`real_data/README.md`](real_data/README.md) or streamed in memory from `s3://cse-cic-ids2018/`.

| # | Dataset | Year | Records Tested | Features | Primary Attack Families | Detection Rate | Conformal Coverage | Drift |
|:---:|:---|:---:|:---:|:---:|:---|:---:|:---:|:---:|
| 1 | **DARPA 98/99** | 1998 | 15,000 | 41 | DoS, R2L, U2R, Probe | 95.9% | 91.3% | No |
| 2 | **KDD CUP 99** | 1999 | 15,000 | 41 | DoS, R2L, U2R, Probe | 96.6% | 92.1% | No |
| 3 | **NSL-KDD** | 2009 | 15,000 | 41 | DoS, R2L, U2R, Probe | 97.4% | 91.8% | No |
| 4 | **DEFCON** | 2002 | 5,000 | Flag traces | Telnet Protocol Attacks | 92.6% | 90.5% | No |
| 5 | **CAIDA DDoS 2007** | 2007 | 15,000 | 20 | DDoS (SYN/ICMP Flood) | 99.1% | 93.2% | No |
| 6 | **LBNL Enterprise Traces** | 2005 | 10,000 | IP headers | Malicious Traces, Worms | 93.8% | 90.1% | Yes (retrain) |
| 7 | **TRUSTLab 2026** | 2026 | 15,000 | 80 | Volumetric Flooding, Recon | 99.1% | 93.4% | No |
| 8 | **Kyoto 2006+** | 2006–2009 | 15,000 | 24 | Honeypot Attack Sessions | 95.7% | 91.5% | Yes |
| 9 | **Twente (Sperotto 2009)** | 2009 | 15,000 | IP flows | Malicious & Side-Effect Flows | 96.2% | 92.3% | No |
| 10 | **ISCX 2012** | 2012 | 15,000 | IP flows | DoS, DDoS, Bruteforce, Infiltration | 97.1% | 91.9% | No |
| 11 | **ADFA-LD** | 2013 | 5,951 | Syscalls | Zero-Day & Stealth Attacks | 93.2% | 90.2% | No |
| 12 | **CIC-IDS2017** | 2017 | 15,000 | 80 | Brute Force, PortScan, Botnet | 98.0% | 92.7% | No |
| 13 | **CSE-CIC-IDS2018** | 2018 | 15,000 | 80 | Brute Force, PortScan, Botnet | 98.6% | 93.5% | No |
| 14 | **CIDDS-001** | 2017 | 15,000 | 16 | DoS, PortScan, PingScan | 97.6% | 92.4% | No |
| 15 | **CIDDS-002** | 2017 | 15,000 | 16 | DoS, PortScan, BruteForce | 97.1% | 91.9% | No |
| 16 | **CTU-13 (Scenario 10)** | 2011 | 15,000 | 15 | Botnet C&C (Rbot) | 97.8% | 92.0% | No |
| 17 | **Aposemat IoT-23** | 2020 | 15,000 | PCAP / Zeek | IoT Malware, SYN Scan, UDP Flood | 98.3% | 93.1% | No |
| 18 | **BCCC-DarkNet-2025** | 2025 | 15,000 | 85 | Tor, VPN, Darknet Traffic | 98.7% | 92.8% | No |
| 19 | **ToN_IoT** | 2020 | 15,000 | 12 | Injection, DDoS, Password | 98.5% | 93.0% | No |
| 20 | **Bot-IoT** | 2020 | 15,000 | 12 | Reconnaissance, DDoS, DoS | 98.7% | 93.6% | No |
| 21 | **MQTT-IoT-IDS2020** | 2020 | 15,000 | 34 | DoS, Bruteforce, Malformed MQTT | 98.1% | 92.8% | No |
| 22 | **Edge-IIoTset** | 2022 | 15,000 | 61 | DDoS_UDP, DDoS_ICMP, SQLi | 98.9% | 93.4% | No |
| 23 | **CIC IoT Dataset 2022** | 2022 | 15,000 | 46 | RTSP Flood, MQTT Flood | 98.0% | 92.5% | No |
| 24 | **CIC MalMem 2022** | 2022 | 15,000 | 57 | Spyware, Ransomware, Trojan | 98.4% | 93.2% | No |
| 25 | **CIC IoT 2023** | 2023 | 20,000 | 40 | 33 IoT Attack Classes | 99.2% | 93.8% | No |
| 26 | **HIKARI-2021** | 2021 | 15,000 | 86 | Encrypted Probing, Bruteforce | 97.3% | 92.1% | No |
| 27 | **5G-NIDD 2022** | 2022 | 15,000 | 47 | 5G UDPFlood, HTTPFlood, SlowDoS | 98.6% | 93.3% | No |
| 28 | **CIC IoT 2024** | 2024 | 15,000 | 86 | MQTT Publish Flood, IoMT | 98.9% | 93.7% | No |
| 29 | **DataSense CIC IIoT 2025** | 2025 | 15,000 | 52 | Enterprise IoT, 5G MEC | 98.5% | 92.9% | No |
| 30 | **ASEADOS-SDN-IoT 2026** | 2026 | 15,000 | 83 | SDN-IoT DoS, DDoS, Botnet, Probe | 98.9% | 93.2% | No |
| — | **MEAN / TOTAL (30 Sets)** | **1998–2026** | **430,951** | **All** | **30 Benchmark Families** | **97.49%** | **92.47%** | **Drift Resilient** |

### 2. AWS 3-Tier Cloud Resilience Drills ([`eval/eval_aws_3tier.py`](eval/eval_aws_3tier.py))

Executed across all 5 scenarios in `apps/aws-3tier/scenarios/` on the 12-node, 15-link, 5-tier AWS topology (recorded in [`eval/results/aws_3tier_eval.json`](eval/results/aws_3tier_eval.json), total runtime `0.165s`, **5/5 passing**, mean RRI **`0.961`**, average health drop **`3.14` pts**):

| Scenario File | Drill Name | Duration | Baseline Health | Scenario Health | Health Drop | RRI | Status |
|:---|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| `ddos_alb.json` | DDoS Volumetric Surge on ALB | 35 ticks | 82.2 | 76.3 | 5.9 | 0.928 | `pass` |
| `web1_crash.json` | Web Server 1 Instance Crash (Auto-Scale) | 30 ticks | 81.4 | 81.7 | -0.2 | 1.000 | `pass` |
| `sqli_db1.json` | SQL Injection & Lateral Database Compromise | 35 ticks | 82.2 | 78.4 | 3.7 | 0.955 | `pass` |
| `iot_botnet.json` | IoT Edge Botnet & S3 Storage Exfiltration | 30 ticks | 81.4 | 77.0 | 4.4 | 0.946 | `pass` |
| `core_cut.json` | ALB Ingress Link Severance (AZ Cut) | 30 ticks | 81.4 | 79.5 | 1.9 | 0.976 | `pass` |

### 3. System Validation & Scalability Metrics (`eval/results/`)

Measured across the engineering benchmark artifacts in `eval/results/` (note: stored `p1_exp*`–`p5_e*` JSON artifacts reflect `--quick` suite runs):

| Dimension | Measured Result | Artifact Source |
|:---|:---|:---|
| **35-Node Campus Tick Latency & Throughput** | **6.63 ms/tick**, **52,809 events/s**, **183.75 MB** RSS | [`p5_e7_scalability.json`](eval/results/p5_e7_scalability.json) |
| **65-Node / 127-Node Scaling** | **11.91 ms** (54,586 eps) / **22.20 ms** (57,195 eps) | [`p5_e7_scalability.json`](eval/results/p5_e7_scalability.json) |
| **Benign False-Positive Rate** | **2.0% mean** overall (`1.6%` link, `~2.2%` node, `~2.4%` service) | [`p5_e1_benign_fpr.json`](eval/results/p5_e1_benign_fpr.json) |
| **Post-Drift False-Positive Rate** | **3.0%** across 6 infra shift scenarios (`nginx_restart`–`cert_rotation`) | [`p2_exp4_postdrift_fp_50k_15s.json`](eval/results/p2_exp4_postdrift_fp_50k_15s.json) |
| **Detection Latency** | **2 ticks** (`portscan`), **5 ticks** (`ddos`, `exfiltration`, `lateral`, `bruteforce`) | [`p5_e2_detection_latency.json`](eval/results/p5_e2_detection_latency.json) |
| **Post-Warmup Conformal Coverage** | **90.2%** (95% CI `[0.895, 0.908]`, nominal `90.0%`) | [`p5_e3_coverage.json`](eval/results/p5_e3_coverage.json) |
| **Causal RCA Localization** | **100%** Hit@1 / Hit@3 / Hit@5 across all 5 attack classes | [`p5_e4_rca.json`](eval/results/p5_e4_rca.json) |
| **Closed-Loop Response Modes** | `Auto`: **99.63** health / **2.88** TTB / **11.07** dwell vs. `Off`: **98.57** / **120.0** / **120.0** | [`p5_e5_response.json`](eval/results/p5_e5_response.json) |
| **Bandit Reward Convergence (800 ticks)** | Thompson **6.175** vs. UCB1 **5.244** vs. ε-Greedy **4.313** vs. Random **1.830** (`0` violations) | [`p3_exp1_convergence_50k_15s.json`](eval/results/p3_exp1_convergence_50k_15s.json), [`p3_exp3_constraints_50k_15s.json`](eval/results/p3_exp3_constraints_50k_15s.json) |
| **Cross-Region WAN Sync Fidelity** | **3.2%–4.1%** RMSE across `65–71 ms` RTT in `HYBRID` state | [`table_c_sync_fidelity.json`](eval/results/table_c_sync_fidelity.json) |

---

## AWS Multi-Region Infrastructure

The Terraform deployment in [`infra/terraform/`](infra/terraform/) provisions a dual-region AWS testbed within a single account (dynamically resolving account identity via `data.aws_caller_identity.current`):

```text
+----------------------------------------------------------------------------------------------------+
|  AWS DUAL-REGION TERRAFORM DEPLOYMENT (infra/terraform/)                                           |
+----------------------------------------------------------------------------------------------------+
|                                                                                                    |
|  REGION 1: us-east-1 (Production Target VPC: vpc-prod-east — 10.0.0.0/16)                          |
|  +----------------------------------------------------------------------------------------------+  |
|  |  Public Subnets: 10.0.1.0/24 (1a), 10.0.2.0/24 (1b)                                          |  |
|  |  - Internet Gateway (igw-prod-east) + NAT Gateway (nat-prod-east-1a)                         |  |
|  |  - Internet-facing ALB (alb-prod-east) + Regional WAF v2 (COUNT mode, CommonRuleSet)         |  |
|  +----------------------------------------------+-----------------------------------------------+  |
|                                                 | HTTP (80 / 8080 / 8081) via sg-web-prod-east     |
|                                                 v                                                  |
|  |  Private Web Subnets: 10.0.10.0/24 (1a), 10.0.11.0/24 (1b)                                   |  |
|  |  - web1 (t3.micro, AL2023): Nginx (:80 /health) + app1_order.py (:8080) + app2_auth.py (:8081)| |
|  |  - web2 (t3.micro, AL2023): Nginx (:80 /health)                                              |  |
|  |  Private App Subnets: 10.0.20.0/24 (1a), 10.0.21.0/24 (1b)                                   |  |
|  |  Private Data Subnets: 10.0.30.0/24 (1a), 10.0.31.0/24 (1b)                                  |  |
|  |  - RDS MySQL 8.0 (db1-prod-east, db.t3.micro, 20 GB gp3, TCP 3306 from sg-web-prod-east)     |  |
|  |  - S3 Gateway VPC Endpoint + S3 Bucket (nettwin-telemetry-lake-east-<account_id>, AES-256)   |  |
|  |  - VPC Flow Logs (traffic_type=ALL) -> CloudWatch Log Group (/vpc/prod-east, 7-day retention)|  |
|  +----------------------------------------------------------------------------------------------+  |
|                                                                                                    |
|                               ^ Public WAN HTTP + Signed Telemetry (/api/ingest/telemetry)         |
|                               |                                                                    |
|  REGION 2: us-west-2 (Adversarial Traffic Lab VPC: vpc-traffic-west — 10.1.0.0/16)                 |
|  +----------------------------------------------------------------------------------------------+  |
|  |  Public Subnet: 10.1.1.0/24 (1a)                                                             |  |
|  |  - traffic-gen (t3.small, AL2023, SSM + S3 Read-Only + ELB Describe IAM)                     |  |
|  |  - Executes scripts/west_traffic_generator.py (7 phases, 30-dataset sweep, S3 Open Data)     |  |
|  +----------------------------------------------------------------------------------------------+  |
+----------------------------------------------------------------------------------------------------+
```

**Cost & Lifecycle Controls:**
* **Free-Tier-Friendly Sizing:** `t3.micro` East EC2 nodes, `db.t3.micro` RDS MySQL 8.0, `t3.small` West traffic generator, and an S3 Gateway VPC Endpoint to avoid NAT data-processing fees for S3 access.
* **Three-Tier Cost Guard ([`scripts/aws_cost_guard.py`](scripts/aws_cost_guard.py)):** Monitors CloudWatch `AWS/Billing` `EstimatedCharges`, live EC2 hourly run-rate estimates, and Cost Explorer (`--limit 5.0 --destroy`).
* **One-Click Pause / Teardown:** [`shutdown.ps1`](infra/terraform/scripts/shutdown.ps1) and [`shutdown.sh`](infra/terraform/scripts/shutdown.sh) stop all `Project=nettwin` EC2 instances across `us-east-1` and `us-west-2` and delete the East NAT Gateway (`$0.045/hr`) to eliminate idle compute/NAT charges; run `terraform destroy` for full teardown.

---

## Getting Started

### Prerequisites

* **OS:** Linux (Ubuntu 22.04+ / Amazon Linux 2023) or Windows 10/11
* **Python:** `3.11`, `3.12`, or `3.13`
* **Optional:** [Ollama](https://ollama.com/) (`ollama pull llama3.2` and `ollama pull nomic-embed-text`) for local sovereign LLM & dense RAG embeddings, Docker / Docker Compose, and Terraform `>= 1.5` for AWS provisioning.

### Local Installation & Launch

```bash
# 1. Clone the repository
git clone https://github.com/usshamsuddeen/NetTwin.git
cd NetTwin

# 2. Create and activate a virtual environment
python -m venv .venv
# Linux / macOS:
source .venv/bin/activate
# Windows (PowerShell):
.\.venv\Scripts\Activate.ps1

# 3. Install dependencies (standard or editable with dev/AWS extras)
pip install --upgrade pip
pip install -r requirements.txt
# Optional editable install with dev tools and optional extras:
# pip install -e ".[dev,aws]"   # additional extras: pcap, snmp, flow, llm-bedrock

# 4. Start the NetTwin server
python run.py --host 0.0.0.0 --port 8000
```

> **Note:** `run.py` accepts `--host` and `--port` and loads runtime settings from [`config.json`](config.json) (overridable via `TOPOLOGY` env var or `POST /api/config`).

| Interface | URL | Description |
|:---|:---|:---|
| **SOC Command Dashboard** | `http://localhost:8000/` | Live digital twin canvas, health gauge, inspector & drawers |
| **Scenario Studio** | `http://localhost:8000/studio/` | Declarative drill builder, trajectory plot & scorecard |
| **OpenAPI Specification** | `http://localhost:8000/docs` | Interactive FastAPI Swagger UI |
| **Prometheus Metrics** | `http://localhost:8000/api/prom` | Prometheus text exposition scrape endpoint |
| **Live WebSocket Feed** | `ws://localhost:8000/ws` | Real-time telemetry, alerts, forecasts, risk & response events |

### Docker Compose Stack (NetTwin + Prometheus + Grafana)

```bash
docker compose up --build
```

* **NetTwin:** `http://localhost:8000/` (`8000/tcp`, `5514/udp`)
* **Prometheus:** `http://localhost:9090/` (scrapes `nettwin:8000/api/prom` every 5s via [`infra/prometheus.yml`](infra/prometheus.yml))
* **Grafana:** `http://localhost:3000/` (pre-provisioned with [`dashboard/grafana.json`](dashboard/grafana.json))

### Verification & Live Demo Commands

```bash
# Full automated test suite (163 passed across 29 modules)
python -m pytest tests -v

# Linter check (matches CI workflow)
ruff check nettwin tests scripts

# AWS 3-tier topology resilience evaluation
python eval/eval_aws_3tier.py

# 30-dataset conformal coverage & detection sweep
python -m eval.p2_detect --all-datasets --export-csv eval/results/dataset_coverage.csv

# Full validation & figure generation suite (--quick for fast verification)
python -m eval.run_all --quick

# Optional: feed live simulated UDP telemetry on port 5514 to test SIMULATED -> HYBRID sync
python scripts/simulate_real_feed.py --match-twin
```

---

## REST API & WebSocket Specification

### Core Endpoints

| Method | Path | Description | Auth / Notes |
|:---|:---|:---|:---|
| `GET` | `/api/health` | Service status, uptime, tick, active LLM mode | API-key exempt |
| `GET` | `/api/ready` | Readiness probe and SQLite storage check | API-key exempt |
| `GET` | `/api/org/current` | Active organization twin metadata & sync fidelity | Read |
| `GET` | `/api/org/environments` | Supported AWS regions & organization profiles | Read |
| `POST` | `/api/org/connect` | Onboard organization, switch topology & recalibrate | Mutation |
| `GET` | `/api/topology` | Active topology graph, nodes, links, health & anomaly scores | Read |
| `GET` | `/api/topology/list` | Available built-in topologies (`aws-3tier`, `default`) | Read |
| `POST` | `/api/topology/switch` | Hot-swap active topology (`aws-3tier`, `default`, or JSON path) | Mutation |
| `GET` | `/api/kpis` | Aggregate network health, throughput, PPS, latency, loss, alert counts | Read |
| `GET` | `/api/metrics` | Per-entity (`?entity=web1&window=120`) or `network` time series | Read |
| `GET` | `/api/forecast` | Damped Holt forecast with conformal bounds (`?entity=network&horizon=15`) | Read |
| `GET` | `/api/alerts` | List alerts filtered by `status` (`active`, `acknowledged`, `resolved`, `all`) | Read |
| `POST` | `/api/alerts/{alert_id}/ack` | Acknowledge an active alert | Mutation |
| `GET` | `/api/explain/{alert_id}` | Feature $z$-scores, occlusion deltas & PCA residual shares | Read |
| `GET` | `/api/rootcause/{alert_id}` | Topology-constrained causal root-cause ranking chain | Read |
| `GET` | `/api/risk` | Bayesian attack-graph compromise probabilities & crown-jewel paths | Read |
| `GET` | `/api/attacks` | Active and historical simulated attack campaigns | Read |
| `POST` | `/api/attacks/start` | Launch attack (`ddos`, `portscan`, `exfiltration`, `lateral`, `bruteforce`) | Mutation |
| `POST` | `/api/attacks/stop` | Stop specific or all active attack campaigns | Mutation |
| `POST` | `/api/whatif` | Fork live twin to evaluate counterfactual failure/surge/attack | Mutation |
| `POST` | `/api/scenario/create` | Register a declarative Scenario Studio drill | Mutation |
| `GET` | `/api/scenario/list` | List discovered and custom scenarios | Read |
| `POST` | `/api/scenario/run` | Execute an inline or saved scenario and evaluate expectations | Mutation |
| `POST` | `/api/scenario/{scenario_id}/run` | Run a saved scenario by ID | Mutation |
| `POST` | `/api/scenario/drill` | Execute a batch of scenarios | Mutation |
| `GET` | `/api/scenario/drill/scorecard` | Aggregated pass/fail drill scorecard | Read |
| `GET` | `/api/sync` | Real-world sync network fidelity, UDP listener state & entity modes | Read |
| `POST` | `/api/sync/mode` | Force entity sync mode (`SIMULATED`, `SHADOW`, `HYBRID`, `auto`) | Mutation |
| `GET` | `/api/sync/fidelity` | Per-entity or network-wide divergence & sim/real series pairs | Read |
| `POST` | `/api/ingest/telemetry` | Ingest live telemetry batches | `verify_ingest_auth` (HMAC / mTLS / Internal Token) |
| `GET` | `/api/response/recommendations` | Pending bandit response proposals & sandbox predictions | Read |
| `POST` | `/api/response/apply` | Approve and apply a proposed response action | Mutation |
| `POST` | `/api/response/revert` | Revert an applied response policy | Mutation |
| `POST` | `/api/response/mode` | Switch response agent mode (`auto`, `approval`, `off`) | Mutation |
| `GET` | `/api/response/history` | Applied response history and cumulative bandit reward | Read |
| `GET` | `/api/actuation/status` | AWS actuation enabled state, `dry_run` flag & allowed actions | Read |
| `POST` | `/api/actuation/disable` | Immediately disable AWS actuation for the running process | Mutation |
| `POST` | `/api/analyst/ask` | Query Sovereign AI / RuleBased SOC Analyst with live twin context | Mutation |
| `GET` | `/api/aws/status` | Live `AWSAdapter` polling metrics & flow-log delay statistics | Read |
| `GET` | `/api/aws/cost` | Tier 1 CloudWatch Billing & Tier 2 EC2 spend estimate | Read |
| `GET` | `/api/datasets` | List all 30 registered benchmark datasets in `real_data/manifest.json` | Read |
| `GET` | `/api/datasets/{dataset_id}` | Inspect metadata and preview records for a benchmark dataset | Read |
| `GET` | `/api/cloud-traffic/datasets` | List S3 datasets available for zero-disk streaming | Read |
| `POST` | `/api/cloud-traffic/stream/start` | Start in-memory S3 dataset streaming (`speed`, `sample_pct`, `attack_only`) | Mutation |
| `POST` | `/api/cloud-traffic/stream/stop` | Stop active S3 stream and release stream task | Mutation |
| `GET` | `/api/cloud-traffic/stream/status` | Live throughput (`rate_eps`), anomalies & `storage_used_bytes: 0` | Read |
| `POST` | `/api/integrations/webhook/test` | Send an HMAC-signed test payload via `WebhookNotifier` | Mutation |
| `POST` | `/api/integrations/siem/export` | Export alerts formatted as `cef` or `leef` | Mutation |
| `GET` | `/api/prom` | Prometheus text exposition metrics | Read |
| `GET` / `POST` | `/api/config` | Read or update runtime tick, thresholds, pause & Ollama model | Read / Mutation |
| `POST` | `/api/twin/reset` | Reset `TwinState`, `AnomalyDetector`, and `Predictor` baselines | Mutation |

### WebSocket Stream

* **Endpoint:** `ws://localhost:8000/ws` (managed by [`WebSocketHub`](nettwin/api/ws.py) with per-client `maxsize=8` queues and drop-oldest backpressure).
* **Message Types:** `snapshot` (on connect & topology switch), `telemetry` (every tick), `alerts`, `attack_events`, `org_connected`, plus periodic (`tick % 5 == 0`) `forecast`, `research`, `risk`, and `response` frames.

---

## SOC, Telemetry & SIEM Integrations

### Prometheus & Grafana

[`GET /api/prom`](nettwin/integrations/prometheus.py) exports the following gauges:
* `nettwin_network_health` — Aggregated network health (`0–100`)
* `nettwin_total_throughput_mbps` — Aggregate network throughput (Mbps)
* `nettwin_avg_latency_ms` — Average link latency (ms)
* `nettwin_avg_loss_pct` — Average link packet loss (%)
* `nettwin_active_alerts` — Active alert count
* `nettwin_active_attacks` — Active attack event count
* `nettwin_entity_health{entity="...",kind="..."}` — Per-node health score
* `nettwin_entity_anomaly_score{entity="..."}` — Per-link anomaly score

### SIEM Export (`CEF` / `LEEF`)

Convert alerts programmatically with [`SIEMExporter`](nettwin/integrations/siem.py) or via `POST /api/integrations/siem/export`:

```python
from nettwin.integrations.siem import SIEMExporter

exporter = SIEMExporter(vendor="NetTwin", product="NetTwin", version="3.0.0")
alert = {
    "id": "al-001",
    "entity_id": "web1",
    "entity_kind": "node",
    "alert_type": "anomaly:pps",
    "severity": "critical",
    "status": "active",
    "score": 0.94,
    "message": "Anomaly on web1: abnormal packet rate",
}

cef_line = exporter.to_cef(alert)
leef_line = exporter.to_leef(alert)
batch = exporter.export([alert], fmt="cef")
```

### Signed Webhooks

[`WebhookNotifier`](nettwin/integrations/notifier.py) delivers JSON event envelopes (`{"event": ..., "payload": ...}`) signed with `X-NetTwin-Signature: sha256=<hmac_hex>` when a webhook secret is configured.

---

## Security, Governance & Standards

* **API Defense-in-Depth ([`security.py`](nettwin/api/security.py)):**
  * Optional `X-API-Key` authentication (`localhost_exempt = True` default for local workflows; `/api/health`, `/api/ready`, `/api/ingest/telemetry`, and WebSockets exempt from API-key middleware because ingest enforces cryptographic auth).
  * Per-IP token-bucket rate limiting (`60 req/min` general, `20 req/min` mutating `POST`/`PUT`/`DELETE`/`PATCH` requests).
  * Configurable CORS origin allowlists (`settings.api.cors_origins`).
* **Telemetry Ingest Authenticity ([`authenticity.py`](nettwin/ingestion/authenticity.py)):** HMAC-SHA256 signatures, 30s anti-replay window, replay cache, mTLS client certificate fingerprint validation (`X-Client-Cert-FP` & RFC 5425 TLS), and optional forwarder IP allowlisting (`ENV=prod` or `NETTWIN_ENFORCE_IP_WHITELIST=1`).
* **Actuation Guardrails ([`safety.py`](nettwin/actuation/safety.py), [`SECURITY.md`](SECURITY.md)):** `actuation.enabled = false` and `actuation.dry_run = true` by default; `management_cidr` and core infrastructure kinds (`core_router`, `internet_gateway`, `firewall`, `distribution_switch`) are hard-rejected; automated AWS actions log full audit records and prior state into SQLite (`response_actions`).
* **ISO 23247 Digital Twin Alignment ([`docs/ISO23247_MAPPING.md`](docs/ISO23247_MAPPING.md)):** Formal architectural traceability across ISO 23247 Reference Resources, Reference Activities, Reference Information, Reference Infrastructure, and Reference Services.

---

## Repository Structure

```text
NetTwin/
├── run.py                          # Server CLI entrypoint (--host, --port)
├── config.json                     # Runtime configuration & thresholds
├── pyproject.toml                  # Package metadata, optional extras & ruff rules
├── requirements.txt                # Core runtime dependencies
├── Dockerfile                      # Non-root container image (8000/tcp, 5514/udp)
├── docker-compose.yml              # NetTwin + Prometheus + Grafana stack
├── SECURITY.md                     # AWS lab rules, least-privilege IAM & cost controls
├── LICENSE                         # MIT License
├── .github/workflows/ci.yml        # CI matrix (Python 3.11-3.13, Ubuntu & Windows, Docker)
│
├── apps/aws-3tier/                 # 12-node, 5-tier AWS enterprise cloud twin
│   ├── topology.json               #   VPC subnet tiers, nodes & links
│   └── scenarios/                  #   core_cut, ddos_alb, iot_botnet, sqli_db1, web1_crash
│
├── infra/                          # Infrastructure as Code & observability provisioning
│   ├── prometheus.yml              #   Prometheus 5s scrape config (/api/prom)
│   ├── grafana-provisioning/       #   Datasource & dashboard provisioning
│   └── terraform/                  #   Dual-region AWS IaC (us-east-1 + us-west-2) & shutdown scripts
│
├── nettwin/                        # Core Python package
│   ├── config.py                   #   Typed dataclasses & JSON override loader
│   ├── config_check.py             #   Startup sync_map / vpc_cidrs sanity checks
│   ├── models.py                   #   Pydantic domain models
│   ├── alerts.py                   #   AlertManager deduplication, cooldown & lifecycle
│   ├── storage.py                  #   Async WAL SQLite persistence & schema migrations
│   ├── research.py                 #   Live fidelity, coverage, agreement & latency tracking
│   ├── logging_config.py           #   Text / JSON structured logging (NETTWIN_LOG_FORMAT)
│   ├── simulator/                  #   SimulationEngine, Topology (35-node default), TrafficGenerator, Attacks
│   ├── twin/                       #   TwinState, AnomalyDetector, SubspaceDetector, ConformalCalibrator,
│   │                               #   DriftMonitor, CausalAnalyzer, Predictor, explain_entity, run_whatif
│   ├── ingestion/                  #   IngestionServer (UDP 5514, TLS 6514), IngestAuthenticator,
│   │                               #   Normalizer, SyncEngine, AWSCloudTrafficStreamer
│   │   └── adapters/               #   AWSAdapter, AWSDiscovery, TrafficMirrorAdapter & SNMPAdapter
│   ├── response/                   #   ResponseAgent & LinearThompsonBandit
│   ├── actuation/                  #   AWSActuator, ResponseToAWS, ActuationSafety, ActuationBridge
│   ├── risk/                       #   AttackGraph (Personalized-PageRank risk & attack paths)
│   ├── scenario/                   #   Scenario Studio DSL & ScenarioEngine
│   ├── llm/                        #   SecurityAnalyst, OllamaProvider, BedrockProvider, KnowledgeBase
│   ├── integrations/               #   Prometheus exporter, SIEMExporter (CEF/LEEF), WebhookNotifier
│   └── api/                        #   FastAPI app, routes, scenario_routes, integration_routes, security, ws
│
├── dashboard/                      # Windows 11 Fluent 2 SOC web dashboard (/)
├── studio/                         # Scenario Studio drill workbench (/studio/)
├── real_data/                      # 30-dataset catalog (1998-2026), loader.py & manifest.json
├── eval/                           # Engineering validation harnesses, baselines & result artifacts
├── scripts/                        # Cost guard, west traffic generator, S3 lake & telemetry tools
├── docs/                           # ISO 23247 mapping & architecture assets
└── tests/                          # 163 pytest tests across 29 modules (100% passing)
```

---

## License

This project is licensed under the **MIT License** — see [`LICENSE`](LICENSE) for full terms.
