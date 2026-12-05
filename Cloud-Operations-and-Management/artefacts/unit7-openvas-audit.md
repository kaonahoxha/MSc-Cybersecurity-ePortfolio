# Unit 7 — Security Audit of a Docker-Based Cloud Application Using OpenVAS

**Module:** Cloud Operations and Management  
**Programme:** MSc Cyber Security  
**Audit date:** 5 December 2026  
**Target:** OWASP Juice Shop (Docker Desktop, macOS)

## 1. Introduction
Containerisation supports scalable and portable application deployment, but it also introduces risks involving network exposure, configuration, dependencies and access control (Docker, n.d.; NIST, 2017). This audit evaluates a local Docker deployment of OWASP Juice Shop, an intentionally vulnerable training application (OWASP, n.d.b), using Greenbone Community Edition (OpenVAS). It assesses observable network-facing conditions, recommends mitigations and considers the scope and limitations of the results.

## 2. Application architecture and scope

| Component | Configuration |
|---|---|
| Application | OWASP Juice Shop |
| Deployment | Docker Desktop |
| Host OS | macOS |
| Target | 172.18.0.5:3000/TCP |
| Scanner | Greenbone Community Edition / OpenVAS |
| Scanner IP | 172.18.0.6 |
| Greenbone interface | 28.8.0 |

The scope was restricted to the local, authorised containerised application and reachable services. It did not cover public-cloud infrastructure, external networks or production workloads. A local Docker deployment illustrates container security practices but does not replicate every cloud-specific control.

## 3. Methodology
Greenbone feeds were synchronised before an unauthenticated vulnerability assessment. The scan used the *Full and Fast* configuration and the *OpenVAS Default* scanner. Scanning began at approximately **09:00 UTC on 5 December 2026**, finished at approximately **12:13 UTC** and examined one host. The exported report was reviewed with a minimum **QoD reporting filter of 70%**; this is a report filtering threshold, not a statement that the scanner was configured with a 70% detection setting.

## 4. Findings and interpretation

The exported scan identified **nine informational observations (CVSS 0.0; QoD 80%)**. It reported **zero critical, high, medium and low-severity vulnerabilities**.

| Finding | CVSS | Interpretation |
|---|---:|---|
| Services | 0.0 | Web service observed on TCP port 3000 |
| Response Time / No 404 Error Code Check | 0.0 | Non-existent paths may respond with HTTP 200, complicating detection |
| OS Detection Consolidation and Reporting | 0.0 | No reliable best-matching operating system identified |
| Traceroute | 0.0 | Local network route information collected |
| HTTP Security Headers Detection | 0.0 | Some browser hardening headers absent |
| Web Application Scanning Consolidation | 0.0 | Generic web-application scanning was disabled |
| robots.txt Detection | 0.0 | A crawler directive disclosed the path `/ftp` |
| Hostname Determination Reporting | 0.0 | Local hostname resolved through network identification |
| Check Open Ports | 0.0 | Port 3000 was observed open and later closed; cause unconfirmed |

### 4.1 HTTP security headers
The scanner identified missing **Content-Security-Policy**, **Referrer-Policy** and certain cross-origin isolation headers. CSP can reduce the impact of some script-injection scenarios; the absence of an explicit Referrer-Policy may influence the amount of navigation information disclosed, depending on browser defaults and application behaviour.

The response nevertheless included **Permissions-Policy: payment=(self)**, **X-Content-Type-Options: nosniff**, and **X-Frame-Options: SAMEORIGIN**. Missing headers must be evaluated contextually: for example, `X-XSS-Protection` is deprecated and `Sec-Fetch-*` are primarily client request headers rather than expected server response headers (OWASP, n.d.a).

### 4.2 Information disclosure and transport
A `robots.txt` directive accessible to the scanner contained:

```text
User-agent: *
Disallow: /ftp
```

This can reveal a path of interest, but it neither proves the directory contains confidential material nor constitutes access control. The scanner also observed HTTP/1.1 on port 3000. The local laboratory limits immediate exposure, but a comparable production service handling sensitive data should use HTTPS and appropriate TLS termination.

### 4.3 Availability
The scan recorded port 3000 as initially open and subsequently closed. This might indicate a temporary availability issue, but the report does **not** demonstrate that the application crashed or establish its cause. Health checks and resource monitoring would support diagnosis before assigning a confirmed availability defect.

## 5. Risk evaluation and recommendations

The following are **contextual risk priorities**, not the scanner's CVSS classifications or confirmed exploitable vulnerabilities.

| Potential risk | Priority | Recommended response |
|---|---|---|
| No CSP | Medium | Test a restrictive, application-compatible CSP |
| No explicit Referrer-Policy | Low | Set a policy consistent with data-flow requirements |
| `/ftp` path discovery | Low | Verify directory permissions and restrict sensitive resources |
| Unencrypted HTTP | Medium | Use TLS termination for non-laboratory deployment |
| Possible service instability | Medium | Monitor health, resource usage and error logs |
| Incomplete scan coverage | High | Add application- and container-focused security testing |

For container hardening, consider non-root execution, least-privilege Linux capabilities, resource limits, patching and network segmentation (Docker, n.d.; NIST, 2017; OWASP, n.d.c). These are **proposed measures**, not independently verified misconfigurations in the deployed container. Container image scanning (for example, Trivy) could detect dependency issues that may not be visible to a network scanner. Improvements should be validated through re-scanning alongside configuration and application-level checks; **no remediation-and-rescan cycle is claimed in this audit**.

## 6. ISO/IEC 27001:2022 alignment

| Annex A control | Application |
|---|---|
| 8.8 Management of technical vulnerabilities | Identify, prioritise and remediate vulnerabilities |
| 8.9 Configuration management | Baseline container and HTTP configuration |
| 8.20 Networks security | Control network exposure |
| 8.22 Segregation of networks | Isolate the lab/application and supporting infrastructure |
| 8.24 Use of cryptography | Protect traffic with HTTPS/TLS |
| 8.6 Capacity management | Resource controls and availability checks |
| 8.16 Monitoring activities | Collect operational and security evidence |
| 8.29 Security testing in development and acceptance | Repeat testing in deployment workflows |

A network scan contributes evidence to risk assessment but does not on its own establish ISO/IEC 27001 certification or compliance (ISO, 2022).

## 7. Critical evaluation and limitations
Eight network vulnerability tests timed out, including HTTP directory traversal/file inclusion (**1,800 seconds**), Apache Struts (**320**), Apache Axis2 (**320**), FCKeditor (**320**), Cybozu products (**320**), HTTP server banner enumeration (**600**), Shellshock active check (**600**) and sensitive file disclosure (**900**). Timeouts indicate incomplete checks, **not confirmed vulnerabilities**.

The exported report also indicated that generic web-application scanning was **disabled**. This matters because OWASP Juice Shop contains deliberate application-level weaknesses; no severity-rated scanner findings should not be mistaken for proof of application security. The assessment did not establish whether business logic, authentication, authorisation or input-validation vulnerabilities were absent. A layered evaluation could supplement OpenVAS with OWASP ZAP, container image analysis and authorised manual testing. Results from this single local host cannot be generalised to production hybrid-cloud deployments.

## 8. Conclusion
The completed OpenVAS assessment produced nine informational findings and no severity-rated vulnerabilities, but its timeouts and disabled generic web-application scanning meaningfully limit assurance. The exercise demonstrates the value of combining network vulnerability assessment with configuration review, container security testing and application-focused validation rather than treating an automated report as a definitive security verdict.

## References
Docker (n.d.) *Docker Engine security*. Available at: https://docs.docker.com/engine/security/ (Accessed: 5 December 2026).

Greenbone (2026) *OWASP Juice Shop Security Audit: Automated Scan Report*. 5 December. Unpublished laboratory assessment.

ISO (2022) *ISO/IEC 27001:2022 — Information security, cybersecurity and privacy protection — Information security management systems — Requirements*. Geneva: International Organization for Standardization.

NIST (2017) *Application Container Security Guide*. NIST Special Publication 800-190. Available at: https://doi.org/10.6028/NIST.SP.800-190 (Accessed: 5 December 2026).

OWASP (n.d.a) *OWASP Secure Headers Project*. Available at: https://owasp.org/www-project-secure-headers/ (Accessed: 5 December 2026).

OWASP (n.d.b) *OWASP Juice Shop*. Available at: https://owasp.org/www-project-juice-shop/ (Accessed: 5 December 2026).

OWASP (n.d.c) *Docker Security Cheat Sheet*. Available at: https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html (Accessed: 5 December 2026).

---
**Evidence note:** This Markdown e-Portfolio entry is a readable transcription of the written report and findings. The original full scan PDF and submitted Word document remain in the University of Essex Online forum post; they have not been uploaded as binaries here.
