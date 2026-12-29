\# Security Advisory \& EU CRA Vulnerability Triage Note

\*\*Target System:\*\* Marine Power \& Energy Management Controller (Zone 2 — SL-T 3)  

\*\*SBOM Reference:\*\* `sbom-we-control-mock.json` (CycloneDX JSON, Alpine 3.18 embedded runtime)  



\## 1. Vulnerability Summary

\* \*\*CVE ID:\*\* `CVE-2026-85091`

\* \*\*Affected Component:\*\* `zlib` (`1.2.13-r1`, type: `apk`)

\* \*\*Grype Severity / EPSS / Risk:\*\* `High` | EPSS: `0.6% (48th percentile)` | Risk Score: `0.4`

\* \*\*Upstream Fix Status:\*\* \*\*No upstream package patch available\*\* (`alpine:3.18` reached End-of-Life; requires base image migration or compensating controls).



\## 2. Marine OT Reachability \& Impact Assessment

\* \*\*Component Function:\*\* `zlib` provides data compression/decompression libraries used by telemetry serialization and diagnostic utilities on the embedded controller.

\* \*\*Network Exposure (IEC 62443-3-3):\*\* The controller is isolated inside \*\*Zone 2 (SL-T 3)\*\* with zero direct exposure to public networks or vessel IT systems.

&#x20; \* \*\*Conduit A (Ship IAS ↔ Zone 2):\*\* Protected by a stateful industrial firewall permitting only allowlisted Modbus TCP / OPC UA traffic.

&#x20; \* \*\*Conduit C (Remote Shore ↔ Zone 2):\*\* Restricted behind a hardened DMZ jump host and a \*\*crew-controlled physical key-switch\*\* onboard (\*\*IACS UR E27 Req 4.3\*\*).

\* \*\*Effective Onboard Risk:\*\* \*\*Low-to-Medium (Mitigated)\*\* — An attacker cannot send crafted compressed payloads to `zlib` without first bypassing physical onboard access controls or compromising an authenticated Zone 2 node.



\## 3. Compensating Controls (IEC 62443 \& IACS UR E27)

Because no drop-in `apk` patch exists for the legacy OS branch, the following compensating controls apply until the next major firmware release:

1\. \*\*Input Validation \& Payload Limits:\*\* Enforce strict packet size and payload inspection at the Zone 2 OPC UA / Modbus gateway (\*\*IEC 62443-3-3 SR 3.5\*\*).

2\. \*\*Principle of Least Functionality:\*\* Disable unused compression features in telemetry services and strip non-essential utilities from the runtime image (\*\*IACS UR E27 Req 2.2\*\*).

3\. \*\*Remote Session Governance:\*\* Keep remote diagnostic access disabled by default via the onboard physical key-switch and log all DMZ jump host sessions (\*\*IACS UR E27 Req 2.8 \& 4.3\*\*).



\## 4. Remediation \& EU Cyber Resilience Act (CRA) Workflow

\* \*\*Long-Term Remediation:\*\* Migrate the embedded controller base runtime from `alpine:3.18` (EOL) to a supported LTS branch (e.g., `alpine:3.21+` or Yocto LTS) with patched `zlib`, regenerate and sign the updated CycloneDX SBOM, and deploy during scheduled port/dry-dock maintenance.

\* \*\*EU CRA Compliance Action (Article 14):\*\*

&#x20; \* Record the unpatched EOL component and compensating controls in the product's \*\*Vulnerability Handling \& SBOM Registry\*\*.

&#x20; \* \*\*T + 24 Hours:\*\* Submit an \*Early Warning Notification\* to the designated CSIRT/ENISA if active exploitation is observed in the maritime sector.

&#x20; \* \*\*T + 72 Hours:\*\* Submit a formal \*Vulnerability Notification\* detailing severity, reachability analysis, and mitigating controls.

&#x20; \* \*\*User Advisory:\*\* Publish a customer security bulletin advising vessel operators and system integrators of the compensating firewall/key-switch controls and upcoming firmware update window.



