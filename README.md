# OWASP Juice Shop | Web Application Penetration Testing

**Seun Adisa · Independent cybersecurity portfolio · December 2026**

Independent assessment of an intentionally vulnerable OWASP Juice Shop instance, conducted in a VMware lab on 15–18 December 2026. The exercise covers deployment, network reconnaissance, web fingerprinting and manual authentication testing.

## Scope and architecture

Kali Linux (assessment workstation) → VMware host-only network → Ubuntu (192.168.127.128) → Docker → OWASP Juice Shop (TCP 3000).

Tools: Nmap 7.99, WhatWeb, curl, Burp Suite Community Edition, md5sum, Docker and VMware Workstation.

## Methodology

- **Environment preparation (01–10):** Docker dependency conflicts were investigated on Kali; deployment was moved to Ubuntu, where Docker was verified.

- **Network configuration (11–24):** VMware networking was configured, then changed to host-only; connectivity between guests and isolation checks were documented.

- **Application deployment (25–27):** Juice Shop was deployed in Docker on Ubuntu and reached from Kali over HTTP.

- **Reconnaissance (28–31):** Nmap host discovery, full TCP scan, service probing and OS fingerprinting were performed.

- **Web enumeration (32a–35):** WhatWeb, curl and Burp Proxy identified the application, response headers and login traffic.

- **Manual validation (36–41):** Burp Repeater established a failed-login baseline, tested input handling and exposed a database error; local MD5 comparison verified the submitted password digest.

## Network results

TCP 22, 443, 1514, 1515, 3000 and 55000 were open; 65,529 were closed. OpenSSH 9.6p1 Ubuntu was identified on 22; HTTPS on 443; Juice Shop HTTP on 3000 was confirmed by WhatWeb. Other service labels remained unverified. OS fingerprinting returned no exact match; the SSH banner supports Ubuntu Linux.

## Findings

| ID | Finding | Severity | Evidence |
|---|---|---|---|
| F01 | SQL injection in login query | High | [36](evidence/36-burp-repeater-authentication-baseline.png), [39](evidence/39-sql-query-and-stack-trace-disclosure.png), [40](evidence/40-sql-query-and-stack-trace-disclosure.png) |
| F02 | Verbose database error disclosure | Medium | [39](evidence/39-sql-query-and-stack-trace-disclosure.png), [40](evidence/40-sql-query-and-stack-trace-disclosure.png) |
| F03 | Weak password hashing | High (provisional) | [40](evidence/40-sql-query-and-stack-trace-disclosure.png), [41](evidence/41-weak-password-hashing-verification.png) |
| F04 | Unencrypted authentication transport | Medium | [27](evidence/27-juice-shop-browser-verification.png), [36](evidence/36-burp-repeater-authentication-baseline.png) |
| F05 | Security header hardening gaps | Low (provisional) | [32b](evidence/32b-whatweb-http-response-headers.png), [33](evidence/33-http-security-header-analysis.png) |
| O01 | Wildcard CORS header | Observation | [33](evidence/33-http-security-header-analysis.png) |

### F01 — SQL injection in login query

**Endpoint:** `POST /rest/user/login`  
**Classification:** CWE-89 / OWASP A03:2021

**Evidence:** A normal invalid login returned 401. A single quote appended to the email caused a 500 SQLite error; the disclosed SQL shows the input embedded in the query.

**Impact:** An attacker could potentially alter query logic, bypass authentication or access data. No successful bypass or extraction was demonstrated.

**Remediation:** Use parameterized queries or safe ORM bindings; validate input and add regression tests.

### F02 — Verbose database error disclosure

**Endpoint:** `POST /rest/user/login`  
**Classification:** CWE-209

**Evidence:** The error response exposed SQL text, SQLite, Sequelize and internal application paths.

**Impact:** Internal implementation details can assist further attacks.

**Remediation:** Return generic client errors; retain detailed diagnostics only in protected server logs.

### F03 — Weak password hashing

**Endpoint:** `POST /rest/user/login`  
**Classification:** CWE-916 / OWASP A02:2021

**Evidence:** The MD5 digest of the dummy password Test12345 matches the value embedded in the disclosed authentication query.

**Impact:** Fast unsalted hashing would enable efficient offline guessing if stored hashes were exposed. Storage was not directly inspected.

**Remediation:** Use Argon2id with unique random salts and suitable work factors; migrate legacy hashes.

### F04 — Unencrypted authentication transport

**Endpoint:** `HTTP port 3000`  
**Classification:** CWE-319 / OWASP A02:2021

**Evidence:** Burp captured a JSON login request over plain HTTP; the browser marked the connection not secure.

**Impact:** Credentials could be observed or modified by an adversary with network access. The host-only lab limits exposure.

**Remediation:** Require HTTPS for authentication; redirect HTTP and configure secure cookies and HSTS on HTTPS.

### F05 — Security header hardening gaps

**Endpoint:** `GET / on port 3000`  
**Classification:** CWE-693

**Evidence:** The sampled response included nosniff and SAMEORIGIN, but no Content-Security-Policy was visible.

**Impact:** Reduced defense in depth against browser-side injection; no exploit demonstrated.

**Remediation:** Deploy a tested CSP and review headers across routes.

### O01 — Wildcard CORS header

**Endpoint:** `GET / on port 3000`  
**Classification:** CWE-942 (candidate)

**Evidence:** Access-Control-Allow-Origin: * appeared in the sampled response.

**Impact:** Sensitive cross-origin access was not demonstrated; wildcard access may be intentional for public content.

**Remediation:** Review CORS per endpoint and restrict origins where sensitive data is involved.

## Limitations

Only the local lab target 192.168.127.128 was assessed. No third-party systems, authenticated role testing, successful authentication bypass, database extraction, password-store inspection, UDP scan, or remediation retest were demonstrated. Severity is qualitative and reflects potential production impact, not measured lab exposure or a formal CVSS score.

## Deliverables

- [Full assessment report](Penetration-Testing-Report.pdf)

- [Technical evidence appendix (all 42 screenshots)](Technical-Evidence-Appendix.pdf)
- [Evidence index](evidence/INDEX.md)

## Responsible use

All testing was performed against a deliberately vulnerable local training application. Do not expose this application to public networks.