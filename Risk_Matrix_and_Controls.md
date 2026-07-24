# TradeMaster STRIDE Threat Model
### Risk Matrix & Recommended Controls

---

## Risk Matrix — Consolidated Findings

Findings are prioritized by Likelihood × Impact. Critical/High findings should be remediated first.

| # | Finding | Component(s) | Likelihood | Impact | Priority |
|---|---------|--------------|------------|--------|----------|
| 1 | Single admin credential with no MFA grants total system control if compromised | VPS, FastAPI, Dashboard, DuckDNS | Medium | Critical | **P1 — Critical** |
| 2 | Watchdog/self-healing layer has no independent monitoring — can be silently disabled | Watchdog | Low | Critical | **P1 — Critical** |
| 3 | Audit log (`audit_chain.jsonl`) can be edited by anyone with file access, undermining its purpose | File-based storage | Low | Critical | **P1 — Critical** |
| 4 | VPS represents a single point of failure — one host runs every component with no isolation | VPS | Medium | Critical | **P1 — Critical** |
| 5 | Model file could be tampered with directly, altering trading behavior without visible errors | ML Pipeline | Low | High | **P2 — High** |
| 6 | Broker credentials, if stolen, allow trades that bypass all ML/risk logic entirely | MT5/Exness Connection | Medium | Critical | **P2 — High** |
| 7 | Sensitive data (credentials, trade data, model files) stored/transmitted without encryption | VPS, Email, File Storage | Medium | High | **P2 — High** |
| 8 | Insufficient action-level logging across most components — limited ability to prove what happened after an incident | FastAPI, Dashboard, DuckDNS, MT5 | Medium | Medium | **P3 — Medium** |
| 9 | Email alerting could fail silently, removing visibility into system health without warning | Email Reporting | Low | Medium | **P3 — Medium** |
| 10 | Market data feed could be spoofed/tampered in transit, feeding manipulated data to the ML pipeline | Market Data Feed, ML Pipeline | Low | Medium | **P3 — Medium** |

---

## Recommended Controls

**P1 — Critical Priority**

1. **Implement MFA on all administrative access points** (VPS login, dashboard, DuckDNS remote access). This single control addresses the root cause behind Findings #1, #4, and #6 — the majority of the highest-severity risks in this assessment.
2. **Introduce role-based access** — a reduced-privilege, read-only dashboard account separate from full administrative control, so routine monitoring doesn't require exposing full system control.
3. **Add independent, tamper-evident logging for the Watchdog process** — e.g., forwarding Watchdog health signals to a separate monitoring system (a Wazuh/Sentinel-style pipeline, as demonstrated in Project 1) so its failure or tampering is independently detectable rather than silently invisible.
4. **Protect the audit log's integrity** — e.g., write-once storage, periodic hash-checksums of the log file, or forwarding audit events to a separate, access-restricted system rather than relying solely on a locally editable file.

**P2 — High Priority**

5. **File integrity monitoring on the ML model file** — detect unauthorized modification of model weights, even without full model-security tooling, using basic hash-comparison checks on a schedule.
6. **Encrypt sensitive data at rest and in transit** — broker credentials and configuration should not be stored in plaintext; email reports should be sent over encrypted channels.
7. **Segment broker-level permissions if the broker platform supports it** — explore whether MT5/Exness offers any reduced-permission API tier separate from full account control.

**P3 — Medium Priority**

8. **Expand action-level logging** across FastAPI, Dashboard, and DuckDNS access — log who did what, when, tied to identifiable sessions.
9. **Add a secondary alerting channel** (e.g., SMS or a second email provider) so email-specific failures don't create a total blind spot.
10. **Validate market data feed integrity** — basic sanity-checking of incoming price data (e.g., rejecting statistically impossible price jumps) before it reaches the ML pipeline.

---

## Residual Risk Statement

Even after implementing the recommended controls above, TradeMaster will retain some inherent risk, consistent with any actively-traded, internet-connected financial system:

- **No system is immune to a sufficiently resourced, targeted attack** — MFA and role separation significantly raise the bar for compromise but do not eliminate risk entirely.
- **The single-VPS architecture remains a structural constraint.** Full elimination of the single-point-of-failure risk would require architectural changes (e.g., distributing components across separate hosts), which represents a larger undertaking beyond immediate control implementation.
- **AI/ML-specific risks (model tampering, data poisoning) are an evolving threat category** with fewer mature, off-the-shelf defensive tools compared to traditional IT security — ongoing attention to this space (a core focus of this author's continued security specialization) will be necessary as the field matures.
- **This assessment reflects the system's architecture and known operational practices as of July 2026.** Threat models should be revisited periodically as the system evolves, particularly following any significant architectural change.

This threat model represents a point-in-time assessment. Its value lies not in claiming TradeMaster is "secure," but in providing a prioritized, evidence-based roadmap for meaningfully reducing risk in a real, live financial system.
