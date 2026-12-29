\# Marine DC-Link Power System: IACS UR E27, IEC 62443 \& EU CRA Case Study



\## 1. Project Overview

This case study demonstrates a practical OT/product cybersecurity architecture and vulnerability management workflow for a \*\*marine hybrid/electric propulsion and Power \& Energy Management System (EMS)\*\*. 



Designed from the perspective of an \*\*onboard marine equipment supplier\*\*, this repository maps system-level network segmentation and technical controls to \*\*IACS UR E27\*\* and \*\*ISA/IEC 62443-3-3\*\*, paired with a \*\*CycloneDX Software Bill of Materials (SBOM)\*\* and \*\*EU Cyber Resilience Act (CRA)\*\* vulnerability triage workflow.



\### Repository Contents

\* \[`architecture-diagram.png`](architecture-diagram.png) — High-resolution Zone \& Conduit security architecture diagram.

\* \[`architecture-diagram.drawio`](architecture-diagram.drawio) — Editable draw.io source file for the architecture model.

\* \[`sbom-we-control-mock.json`](sbom-we-control-mock.json) — CycloneDX JSON SBOM generated via \*\*Syft\*\* for a simulated embedded Linux controller runtime (`alpine:3.18`).

\* \[`vuln-report.txt`](vuln-report.txt) — Vulnerability scan output generated via \*\*Grype\*\*.

\* \[`advisory-triage.md`](advisory-triage.md) — Detailed reachability assessment, compensating controls, and EU CRA reporting timeline for `CVE-2026-85091`.



\---



\## 2. Zone \& Conduit Security Architecture (IEC 62443 \& IACS UR E27)



!\[Marine DC-Link Zone and Conduit Architecture](architecture-diagram.png)



\### Security Zones (Asset Grouping \& Target Security Levels)



| Zone | System Domain | Key Assets | Target Security Level |

| :--- | :--- | :--- | :--- |

| \*\*Zone 1\*\* | Ship Integrated Automation System (IAS) \& Bridge | Bridge Workstations, Ship IAS/SCADA Server, Vessel LAN Switch | \*\*SL-T 2\*\* |

| \*\*Zone 2\*\* | Power \& Energy Management System (EMS) | Redundant Main PLC/EMS Controller, Local HMI, Protocol Gateway, Engineering Workstation | \*\*SL-T 3\*\* |

| \*\*Zone 3\*\* | Propulsion Drives \& Energy Storage (ESS) | DC-Link Converter, Propulsion VFD, Battery Management System (BMS), Motor Control Unit | \*\*SL-T 3\*\* |

| \*\*Zone 4\*\* | Shore / Remote Diagnostics (External) | Satellite/VSAT \& 5G Marine Terminal, Vendor Remote Support Laptop | \*\*SL-T 2\*\* |



\### Conduits \& Technical Controls Mapping



| Conduit | Connected Zones | Protocol / Medium | Security Controls \& Regulatory Alignment |

| :--- | :--- | :--- | :--- |

| \*\*Conduit A\*\* | Zone 1 (Ship IAS) ↔ Zone 2 (EMS/PLC) | OPC UA / Modbus TCP | Stateful industrial firewall with strict IP/port/register allowlisting (\*\*IEC 62443-3-3 SR 5.1\*\*, \*\*IACS UR E27 Req 3.1\*\*) |

| \*\*Conduit B\*\* | Zone 2 (EMS/PLC) ↔ Zone 3 (Drives/ESS) | Isolated PROFINET / CAN Bus | Hardwired physical network segmentation; no external IP routing (\*\*IEC 62443-3-3 SR 5.2\*\*, \*\*IACS UR E27 Req 3.2\*\*) |

| \*\*Conduit C\*\* | Zone 4 (Shore) ↔ Zone 2 (EMS/PLC) | Encrypted IPSec VPN via DMZ | Jump host termination, MFA, centralized session logging, and a \*\*crew-controlled physical key-switch\*\* onboard (\*\*IACS UR E27 Req 4.3 \& 2.8\*\*) |



\---



\## 3. SBOM Generation \& EU CRA Vulnerability Triage



Marine embedded controllers frequently run frozen or legacy OS branches where immediate upstream patches may not be available between dry-dock cycles. To model this real-world constraint:



1\. \*\*SBOM Generation:\*\* Generated a CycloneDX SBOM (`sbom-we-control-mock.json`) from an End-of-Life embedded Linux image (`alpine:3.18`) using \*\*Anchore Syft\*\*.

2\. \*\*Vulnerability Scanning:\*\* Evaluated the SBOM against CVE databases using \*\*Anchore Grype\*\* (`vuln-report.txt`), identifying \*\*15 CVEs\*\* across `zlib`, `musl`, and `busybox`.

3\. \*\*Triage \& Compensating Controls (\[`advisory-triage.md`](advisory-triage.md)):\*\*

&#x20;  \* \*\*Focus Finding:\*\* `CVE-2026-85091` (`High` severity, `zlib 1.2.13-r1`) — no upstream `apk` patch available due to EOL base image.

&#x20;  \* \*\*Mitigation:\*\* I Demonstrated how \*\*Conduit A\*\* firewall filtering, \*\*Conduit C\*\* physical key-switch isolation, and payload validation could reduce onboard exploitability until a scheduled LTS base-image migration.

&#x20;  \* \*\*EU CRA Compliance:\*\* Documented the \*\*24-hour early warning\*\* and \*\*72-hour vulnerability notification\*\* workflow required under EU CRA Article 14.



\---



\## 4. Tools \& Standards Referenced

\* \*\*Standards \& Regulations:\*\* IACS UR E27 (Rev.1), IACS UR E26, ISA/IEC 62443-3-3 / 4-2, EU Cyber Resilience Act (CRA)

\* \*\*Tooling:\*\* draw.io (Architecture Modeling), Anchore Syft (CycloneDX SBOM), Anchore Grype (CVE Scanning)



