# Unit 7 – Security Audit of a Docker-Based Cloud Application Using OpenVAS
Module: Cloud Operations and Management  
Programme: MSc Cyber Security  
Student: Kaona Hoxha  
Audit date: 5 December 2026  
## 1. Introduction
Containerisation has become a fundamental component of modern cloud computing, enabling scalable, portable and resource-efficient application deployment. However, containerised environments introduce security risks associated with network exposure, insecure configurations, vulnerable dependencies and insufficient access controls.  
This security audit evaluates OWASP Juice Shop, a deliberately vulnerable web application deployed using Docker Desktop within a local environment. Greenbone Community Edition (OpenVAS) was used to assess the application's network-facing security posture, identify potential weaknesses and recommend appropriate mitigation strategies.  
The assessment also considers the limitations of automated vulnerability scanning and aligns the proposed security improvements with ISO/IEC 27001:2022.  
## 2. Application architecture and audit scope
OWASP Juice Shop was deployed as a Docker container on macOS. Greenbone Community Edition was deployed within the same Docker environment, enabling communication between the vulnerability scanner and the target application.  
Component | Configuration  
Application | OWASP Juice Shop  
Deployment platform | Docker Desktop  
Host operating system | macOS  
Target IP address | 172.18.0.5  
Application port | 3000/TCP  
Vulnerability scanner | Greenbone OpenVAS  
Scanner IP address | 172.18.0.6  
Greenbone interface version | 28.8.0  
The assessment was restricted to the authorised local application and its network-facing services. External systems, production infrastructure and third-party networks were excluded.  
Although the environment was hosted locally rather than on a public cloud platform, it provides a controlled representation of containerised application deployment.  
   
## 3. Security audit methodology
Greenbone Community Edition was configured using its vulnerability feeds, including Network Vulnerability Tests (NVTs), SCAP, CERT and GVMD_DATA.  
Following feed synchronisation, an unauthenticated vulnerability assessment was initiated using the Full and Fast scan configuration.  
Scan parameter | Configuration  
Scan configuration | Full and Fast  
Scanner | OpenVAS Default  
Scan start | 09:00 UTC  
Scan completion | 12:13 UTC  
Duration | 3 hours and 13 minutes  
Hosts scanned | 1  
Minimum Quality of Detection (QoD) | 70%  
Status | Completed  
The methodology included service discovery, port identification, HTTP security header analysis and automated vulnerability detection. Results were subsequently exported as a PDF report for analysis.  
   
*Figure 2. Greenbone vulnerability feed status*
   
*Figure 3. Completed vulnerability assessment *
   
*Figure 4. Scan summary *
## 4. Vulnerability assessment results
The automated security assessment generated nine informational findings, each assigned a CVSS score of 0.0 and a Quality of Detection (QoD) of 80%. No critical, high, medium or low-severity vulnerabilities were reported.  
Severity | Number of findings  
Critical | 0  
High | 0  
Medium | 0  
Low | 0  
Informational | 9  
Total | 9  
However, the absence of classified vulnerabilities should not be interpreted as evidence of a secure application, particularly given the intentionally vulnerable nature of OWASP Juice Shop.  
   
*Figure 5. Vulnerability severity distribution (04a_Report_Overview.png).*
### 4.1 Identified security observations
The nine findings reported by OpenVAS were:  
Finding | CVSS | Security implication  
Services | 0.0 | Web service identified on port 3000  
Response Time / No 404 Error Code Check | 0.0 | Potentially inaccurate vulnerability detection  
OS Detection Consolidation and Reporting | 0.0 | Incomplete operating system identification  
Traceroute | 0.0 | Internal network topology disclosure  
HTTP Security Headers Detection | 0.0 | Insufficient browser-side security controls  
Web Application Scanning Consolidation | 0.0 | Restricted application assessment coverage  
robots.txt Detection | 0.0 | Disclosure of potentially sensitive directory paths  
Hostname Determination Reporting | 0.0 | Internal hostname disclosure  
Check Open Ports | 0.0 | Potential service availability issue  
Source: OpenVAS Security Audit Report, 5 December 2026, pp. 2–7.  
   
*Figure 6. OpenVAS assessment findings (05_Scan_Results.png).*
### 4.2 Missing HTTP security headers
The assessment identified several missing HTTP security headers, including Content-Security-Policy (CSP), Referrer-Policy and cross-origin protection headers.  
The absence of CSP reduces browser-level protection against cross-site scripting and unauthorised resource execution. Similarly, the absence of an explicit Referrer-Policy may increase unintended information disclosure, depending on browser behaviour and application functionality.  
Nevertheless, existing controls were identified:  
• | Permissions-Policy: payment=(self)  
• | X-Content-Type-Options: nosniff  
• | X-Frame-Options: SAMEORIGIN  
These demonstrate partial implementation of browser-side security mechanisms. Furthermore, not every missing header constitutes a security weakness. For example, X-XSS-Protection is deprecated, while Sec-Fetch headers are request headers rather than server response headers. Consequently, automated findings require contextual interpretation rather than unconditional remediation (OWASP, n.d.a).  
   
*Figure 7. HTTP security header assessment (06_Missing_Security_Headers.png).*
### 4.3 Information disclosure
OpenVAS identified a publicly readable robots.txt file containing the following directive:  
User-agent: *  
Disallow: /ftp  
Although robots.txt provides instructions to search engine crawlers, it does not enforce access restrictions. Disclosing the /ftp directory could assist an attacker in identifying potentially sensitive resources.  
However, the assessment did not establish whether confidential files were accessible. The finding therefore represents a potential information disclosure risk rather than a confirmed data breach.  
### 4.4 Unencrypted communication
The application was accessed using HTTP/1.1 over port 3000. Without transport-layer encryption, sensitive information transmitted through the application could potentially be intercepted by an attacker with access to the communication channel.  
Although the immediate exposure is reduced within an isolated laboratory environment, deploying an equivalent configuration in production would introduce confidentiality and integrity risks.  
### 4.5 Service availability
OpenVAS reported that port 3000, initially identified as open, was subsequently detected as closed.  
This observation suggests potential service instability during vulnerability testing. However, insufficient evidence was available to establish whether the application crashed, experienced resource exhaustion or became temporarily unresponsive.  
In a production cloud environment, such behaviour could affect service availability and operational resilience.  
## 5. Risk assessment and mitigation strategies
The following risk ratings represent contextual security judgements rather than CVSS scores generated by OpenVAS.  
Identified risk | Assessed priority | Potential impact | Recommended mitigation  
Missing Content-Security-Policy | Medium | Increased impact of script injection | Implement and test a restrictive CSP  
Missing Referrer-Policy | Low | Unintended information disclosure | Configure an appropriate Referrer-Policy  
Directory disclosure | Low | Increased reconnaissance opportunities | Restrict access to sensitive directories  
Unencrypted HTTP | Medium | Interception of sensitive information | Implement HTTPS using TLS  
Service instability | Medium | Reduced application availability | Implement health checks and resource monitoring  
Incomplete scanning coverage | High | Undetected security weaknesses | Supplement OpenVAS with application and container security testing  
### 5.1 Container hardening
Beyond the network-facing findings, additional container-level security controls should be considered. NIST (2017) emphasises that container security requires protection across images, registries, orchestration platforms, containers and host operating systems.  
Recommended measures include running containers with non-root privileges, restricting unnecessary Linux capabilities, implementing resource limits, maintaining updated container images and applying network segmentation.  
A container image scanner, such as Trivy, could additionally identify vulnerable software dependencies that are not visible through network-based vulnerability scanning.  
These measures are proposed improvements rather than confirmed deficiencies in the current Docker configuration.  
### 5.2 Remediation validation
Following implementation of the recommended controls, a subsequent assessment should be conducted using comparable scan settings.  
However, validation should not rely exclusively on a reduction in reported vulnerabilities. Direct HTTP header inspection, container configuration auditing and application-level security testing should also be performed to establish whether the implemented controls effectively reduce risk.  
## 6. Alignment with ISO/IEC 27001:2022
ISO/IEC 27001:2022 provides a risk-based framework for establishing and maintaining information security management practices. The audit findings and recommended controls can be mapped to relevant Annex A controls.  
Annex A control | Application to the audit  
8.8 – Management of technical vulnerabilities | Regular vulnerability assessments and remediation  
8.9 – Configuration management | Secure Docker and HTTP configurations  
8.20 – Networks security | Restriction of unnecessary network exposure  
8.22 – Segregation of networks | Isolation of application and infrastructure components  
8.24 – Use of cryptography | Implementation of HTTPS and TLS  
8.6 – Capacity management | Container resource limits and availability monitoring  
8.16 – Monitoring activities | Continuous monitoring of application behaviour  
8.29 – Security testing in development and acceptance | Integration of vulnerability assessments into deployment processes  
The assessment supports technical risk identification and treatment planning. Nevertheless, conducting a vulnerability scan alone does not demonstrate ISO/IEC 27001 compliance, which requires broader organisational governance, documented processes and continuous improvement (ISO, 2022).  
## 7. Critical evaluation and limitations
Despite completing the assessment successfully, several limitations significantly affected the reliability and completeness of the results.  
Eight Network Vulnerability Tests timed out during the scan:  
Vulnerability test | Timeout  
HTTP Directory Traversal / File Inclusion | 1,800 seconds  
Apache Struts Detection | 320 seconds  
Apache Axis2 Detection | 320 seconds  
FCKeditor Detection | 320 seconds  
Cybozu Products Detection | 320 seconds  
HTTP Server Banner Enumeration | 600 seconds  
Shellshock Active Check | 600 seconds  
Sensitive File Disclosure | 900 seconds  
   
*Figure 8. Vulnerability test timeouts (07_Scan_Limitations.png).*
These timeouts indicate that certain security checks were not completed, increasing the possibility of false-negative results. Importantly, the timeout messages do not establish that the corresponding vulnerabilities exist.  
Furthermore, the exported report confirmed that generic web application scanning was disabled. This substantially restricted the assessment's ability to evaluate application-specific weaknesses.  
OWASP Juice Shop is intentionally designed to contain web application vulnerabilities. Consequently, the absence of severity-rated findings highlights the distinction between network vulnerability assessment and comprehensive application security testing.  
OpenVAS provides useful infrastructure-level visibility but cannot independently establish the absence of weaknesses involving business logic, authentication, access control or application-specific input validation.  
The assessment was also limited to a single containerised application within a local Docker environment. Therefore, the findings cannot be generalised to production cloud environments, where additional risks involving identity management, orchestration, cloud service configuration and multi-tenancy may exist.  
Future assessments should combine OpenVAS with OWASP ZAP, container image scanning and manual security testing. This layered approach would improve vulnerability coverage and reduce dependence on a single automated assessment tool.  

## 8. Conclusion
The security audit successfully assessed a Docker-based deployment of OWASP Juice Shop using Greenbone Community Edition. Although no severity-rated vulnerabilities were reported, nine informational findings identified potential security weaknesses involving HTTP security headers, information disclosure, unencrypted communication and service availability.  
The eight timed-out vulnerability tests and disabled generic web application scanning substantially limited the assurance provided by the assessment.  
The results demonstrate that automated vulnerability scanning should form one component of a broader security assessment strategy rather than serve as definitive evidence of application security. Combining network scanning, container hardening, application-level testing and continuous monitoring would provide a more comprehensive approach to securing cloud-based containerised applications.  


## References
Docker (n.d.) Docker Engine security. Available at: https://docs.docker.com/engine/security/  
Greenbone (2026) OWASP Juice Shop Security Audit: Automated Scan Report. 5 December 2026. Unpublished laboratory assessment.  
ISO (2022) ISO/IEC 27001:2022 – Information security, cybersecurity and privacy protection — Information security management systems — Requirements. Geneva: International Organization for Standardization.  
NIST (2017) Application Container Security Guide. Special Publication 800-190. Available at: https://doi.org/10.6028/NIST.SP.800-190  
OWASP (n.d.a) OWASP Secure Headers Project. Available at: https://owasp.org/www-project-secure-headers/  
OWASP (n.d.b) OWASP Juice Shop. Available at: https://owasp.org/www-project-juice-shop/  
OWASP (n.d.c) Docker Security Cheat Sheet. Available at: https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html  
