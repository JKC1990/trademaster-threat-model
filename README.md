# TradeMaster STRIDE Threat Model

A full STRIDE-based threat model applied to TradeMaster, a live, self-built autonomous MT5/Exness algorithmic trading system (Python, FastAPI, LSTM + XGBoost). This project demonstrates structured security architecture review applied to a real, production financial system — not a tutorial sandbox.

## Overview

Most security portfolios threat-model hypothetical or tutorial systems. This one is different: TradeMaster is a live system with real capital, a real broker connection, and real operational history. Every finding in this document reflects genuine architectural decisions and tradeoffs, not invented scenarios.

**Methodology:** STRIDE (Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege) applied systematically across all 10 identified system components, followed by a prioritized risk matrix and concrete recommended controls.

## System Architecture

![TradeMaster Architecture](screenshots/trademaster_stride_architecture.png)

TradeMaster runs as a single Windows VPS host containing four core components (FastAPI backend, ML pipeline, watchdog/self-healing orchestration, and file-based storage), connected to five external-facing components: market data feed, MT5/Exness broker connection, DuckDNS remote access, email reporting, and the React dashboard.

## Components Assessed

1. FastAPI Backend
2. React Dashboard
3. DuckDNS Remote Access
4. MT5/Exness Broker Connection
5. Windows VPS (host infrastructure)
6. LSTM + XGBoost ML Pipeline
7. Market Data Feeds
8. Watchdog / Self-Healing Orchestration
9. Email Reporting System
10. File-Based Storage (trade logs, audit chain)

## Key Findings Summary

The assessment identified a recurring architectural pattern across the majority of components: **a single admin-level credential with no MFA grants total control**, with no reduced-privilege access tier available anywhere in the system. This single root cause underlies the highest-priority findings across FastAPI, the dashboard, DuckDNS, the broker connection, and the VPS host itself.

Two additional critical findings stand out for their systemic impact:

- **The Watchdog (self-healing/safety layer) has no independent monitoring of its own.** If compromised or silently disabled, every other safety mechanism (crash recovery, drawdown circuit-breakers, stall detection) could fail without any visible warning, while the system continues to appear operational.
- **The audit log (`audit_chain.jsonl`) can be edited by anyone with file-system access.** Since this file is the intended source of truth for accountability across the whole system, its own lack of integrity protection undermines the value of every other component's logging-based recommendation.

## STRIDE Analysis — Full Table

### 1. FastAPI Backend
| Category | Finding |
|---|---|
| Spoofing | An attacker could send API requests pretending to be the authenticated dashboard, without holding valid session credentials |
| Tampering | An attacker with VPS access could modify backend configuration or trading logic directly on disk |
| Repudiation | Insufficient logging to definitively prove which code path or input triggered a given trade decision |
| Information Disclosure | API keys or credentials could be exposed via plaintext config files or verbose error responses |
| Denial of Service | API endpoints could be flooded, delaying or blocking legitimate trade execution |
| Elevation of Privilege | A component intended only to display data could gain the ability to directly trigger trade actions |

### 2. React Dashboard
| Category | Finding |
|---|---|
| Spoofing | A stolen single password grants full impersonation of the legitimate user, with no MFA or anomaly detection |
| Tampering | Data could be intercepted and altered in transit between dashboard and backend |
| Repudiation | Dashboard actions (e.g., pausing trading, changing risk parameters) aren't logged with timestamp and identity |
| Information Disclosure | Trading details, broker balance, and market data are fully exposed if dashboard access is compromised |
| Denial of Service | Loss of dashboard availability removes visibility and the ability to intervene during critical events |
| Elevation of Privilege | Only one admin-level account exists — access is all-or-nothing, no reduced-privilege tier available |

### 3. DuckDNS Remote Access
| Category | Finding |
|---|---|
| Spoofing | DNS hijacking or spoofing could redirect remote-access traffic to an attacker-controlled server |
| Tampering | Compromised remote access could allow direct modification of server configuration or ML model weights |
| Repudiation | No detailed logging of who connected via remote access, or when |
| Information Disclosure | Unencrypted remote-access traffic could expose credentials or trading data in transit |
| Denial of Service | Disruption to DNS resolution could remove the legitimate user's own remote access capability |
| Elevation of Privilege | No reduced-privilege tier for remote sessions — gaining entry means full VPS control |

### 4. MT5/Exness Broker Connection
| Category | Finding |
|---|---|
| Spoofing | Stolen broker credentials allow direct trading, completely bypassing TradeMaster's ML logic and risk controls |
| Tampering | Broker-level access could allow modification of trade parameters or unauthorized fund transfers |
| Repudiation | No audit trail confirming which system or user initiated a specific trade at the broker level |
| Information Disclosure | Account balance, trade history, and position details are exposed with account access |
| Denial of Service | Legitimate connection could be disrupted, or an attacker could lock out the legitimate user after gaining access |
| Elevation of Privilege | Whoever holds broker login credentials has full trading authority, with no tiered permission system |

### 5. Windows VPS (Host Infrastructure)
| Category | Finding |
|---|---|
| Spoofing | Compromised VPS credentials let an attacker log in indistinguishably from the legitimate administrator |
| Tampering | Full VPS access enables alteration of ML pipeline, trading logic, or broker connection settings |
| Repudiation | Windows Event Logs exist by default but aren't actively monitored or centralized |
| Information Disclosure | Full VPS access exposes all credentials, trading data, model files, and logs on a single unencrypted host |
| Denial of Service | VPS compromise or failure cascades to every dependent component — a single point of failure |
| Elevation of Privilege | Single admin account, no MFA, no separation of duties — the root cause of privilege risk system-wide |

### 6. LSTM + XGBoost ML Pipeline
| Category | Finding |
|---|---|
| Spoofing | Fabricated market data could be fed to the pipeline, manipulating it into generating a specific trade signal |
| Tampering | Model weight files could be directly modified, subtly altering behavior without visible errors |
| Repudiation | Difficult to trace which model version, input data, and decision path led to a specific trade after the fact |
| Information Disclosure | The trained model file could be extracted, potentially revealing proprietary trading strategy (model theft) |
| Denial of Service | Malformed input data could crash the inference pipeline, halting trade signal generation |
| Elevation of Privilege | With no independent risk-check gate, a compromised model effectively gains direct control over real trades |

### 7. Market Data Feeds
| Category | Finding |
|---|---|
| Spoofing | An attacker could inject fabricated price data that appears to come from the legitimate feed |
| Tampering | Data could be subtly altered in transit before reaching the ML pipeline (data poisoning risk) |
| Repudiation | Without logging exact input data at each decision point, bad decisions can't be traced to bad data after the fact |
| Information Disclosure | Low relevance — market data reflects public conditions, not sensitive information |
| Denial of Service | A dropped or frozen feed could cause trading to stall, or worse, act on stale data unknowingly |
| Elevation of Privilege | Not applicable — a one-way data feed grants no control or access rights |

### 8. Watchdog / Self-Healing Orchestration
| Category | Finding |
|---|---|
| Spoofing | Low relevance — an internal process monitor, not an external authentication point |
| Tampering | **Critical finding:** an attacker with VPS access could silently disable stall detection or circuit-breakers |
| Repudiation | No independent record of whether watchdog configuration has been altered |
| Information Disclosure | Low relevance — the watchdog monitors process health, not sensitive trading data |
| Denial of Service | If the watchdog process stops, self-healing behaviors silently stop while the system appears normal |
| Elevation of Privilege | The watchdog likely runs with elevated permissions to restart processes — a high-value target if compromised |

### 9. Email Reporting System
| Category | Finding |
|---|---|
| Spoofing | A fake "TradeMaster alert" email could be used for phishing, impersonating the system's own identity |
| Tampering | Compromised email configuration could suppress critical alerts (e.g., silencing a drawdown warning) |
| Repudiation | Lower risk — email delivery logs provide some natural documentation |
| Information Disclosure | Daily reports contain account and performance data, exposed if the email account is compromised |
| Denial of Service | Silent failure of the email mechanism removes alerting with no indication it has failed |
| Elevation of Privilege | Not applicable — outbound notifications only, no control over TradeMaster itself |

### 10. File-Based Storage (Trade Logs, Audit Chain)
| Category | Finding |
|---|---|
| Spoofing | Not applicable — static files don't authenticate |
| Tampering | No database-level access control — anyone with file access can directly edit stored records |
| Repudiation | **Critical finding:** the audit log itself has no protection against being altered, undermining its purpose |
| Information Disclosure | Trade history and ML decisions are stored in plain, readable text with no encryption |
| Denial of Service | Deletion, corruption, or disk exhaustion could cause total loss of logging and analysis capability |
| Elevation of Privilege | Not applicable — file storage grants no execution or control rights |

## Risk Matrix & Recommended Controls

See [`risk_matrix_and_controls.md`](risk_matrix_and_controls.md) for the full prioritized risk matrix (Likelihood × Impact scoring across all 10 findings) and detailed, actionable recommended controls, organized by priority (P1 Critical → P3 Medium).

## Residual Risk Statement

Even after implementing the recommended controls, TradeMaster retains inherent risk consistent with any actively-traded, internet-connected financial system. The single-VPS architecture remains a structural constraint that MFA and access controls mitigate but don't eliminate. AI/ML-specific risks (model tampering, data poisoning) represent an evolving threat category with fewer mature defensive tools than traditional IT security — an area of continued focus in this author's ongoing security specialization.

This assessment reflects the system's architecture as of July 2026 and should be revisited following any significant architectural change.

## Files

- `risk_matrix_and_controls.md` — full prioritized risk matrix and recommended controls
- `screenshots/` — architecture diagram

## Tech Stack (of the assessed system)

Python · FastAPI · LSTM/XGBoost (TensorFlow, scikit-learn) · MetaTrader 5 · Windows VPS

## Methodology Reference

STRIDE framework (Microsoft) · Risk prioritization via Likelihood × Impact matrix

---
*Part of an ongoing AI Cybersecurity portfolio — see related projects on this profile.*
