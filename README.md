# yok2nserver1-grc-soc-audit

A self-contained Governance, Risk, and Compliance (GRC) and SOC detection audit performed on an Ubuntu 26.04.1 LTS Docker homelab server using open-source tooling (**Wazuh SIEM/SCA** and **Greenbone/OpenVAS**).

## Project Scope & Architecture
- **Target Host:** `yok2nserver1` (Ubuntu 26.04.1 LTS, single-root Docker/Dockge environment)
- **GRC / Compliance Tooling:** Wazuh Agent & Security Configuration Assessment (SCA)
- **Vulnerability Scanning:** Greenbone Community Edition (OpenVAS)
- **SIEM / Detection:** Wazuh Manager, Indexer, and Dashboard

> **Scope Caveat (OS Version Adaptation):** Wazuh v4.8.0 shipped with the *CIS Ubuntu Linux 22.04 LTS Benchmark v1.0.0* policy. The policy's OS version check was adapted to evaluate Ubuntu 26.04.1 LTS; individual findings are triaged manually to account for potential version-mismatch false positives.

## Baseline Results (Wazuh SCA — Dec 2026)

| Metric | Value |
| :--- | :--- |
| Total Checks | 182 |
| Passed | 68 |
| Failed | 112 |
| Not Applicable | 2 |
| **Compliance Score** | **37%** |

![Wazuh SCA Baseline](evidence/screenshots/wazuh-sca-baseline.png)

## Key Triage Decisions (Initial Risk Register)
- **Accepted Risks (`28500`–`28507`):** Separate partitions and strict mount options (`noexec`, `nodev`, `nosuid`) for `/tmp`, `/var`, and `/var/tmp` were formally accepted due to the live single-root disk layout and Docker volume storage requirements in `/var/lib/docker`.
- Full tracking table: [`docs/risk-register.csv`](docs/risk-register.csv)
- Raw baseline export: [`checks.csv`](checks.csv)

## Repository Structure
- `README.md` — Executive summary, scope, and baseline metrics
- `docs/risk-register.csv` — Inherent vs. residual risk triage and remediation decisions
- `checks.csv` — Wazuh SCA baseline export (37%)
- `evidence/screenshots/` — Redacted dashboard evidence

## Next Steps
- [ ] Remediate 3–5 quick-win CIS checks (SSH, UFW, password policy) and capture `evidence/sca-after.csv`
- [ ] Run a Greenbone/OpenVAS *Full and Fast* scan and add prioritized findings to `docs/risk-register.csv`
- [ ] Trigger a controlled failed SSH alert, capture the Wazuh log timeline, and map it to MITRE ATT&CK in `docs/incident-notes.md`
