# CS 305 Software Security - Portfolio Artifact & Reflection

## Overview
This repository contains the completed **Artemis Financial Practices for Secure Software Report** and refactored secure codebase developed as part of CS 305: Software Security at Southern New Hampshire University.

---

## Reflection

### Client Summary & Software Requirements
Artemis Financial is a financial consulting and advisory firm that provides personalized financial planning, investment tracking, and wealth management services to its clients. The company required a software security modernization for their web-based financial application. Artemis Financial needed to protect sensitive financial records, customer personally identifiable information (PII), and internal financial data from interception, tampering, and unauthorized disclosure. Specifically, they required secure data transmission across networks, data integrity validation, and remediation of existing software vulnerabilities without disrupting core business functionality.

### Software Vulnerabilities & The Importance of Secure Coding
During the vulnerability assessment, I effectively utilized static application security testing (SAST) tools, specifically the OWASP Dependency-Check Maven plugin, to audit project dependencies and systematically identify Common Vulnerabilities and Exposures (CVEs). Secure coding is vital because software is the primary gatekeeper for user data and enterprise infrastructure; reactive security or post-breach remediation is significantly more costly and damaging than designing securely from the outset. Software security preserves customer trust, guarantees confidentiality and compliance with financial regulations, and ensures business continuity by preventing costly breaches, legal liabilities, and reputational loss.

### Vulnerability Assessment: Challenges & Insights
The most challenging part of the assessment was differentiating between actionable, high-risk vulnerabilities and false positives or unexploitable library paths. Determining the context of a flagged vulnerability required careful analysis of how the application utilized underlying libraries. The most helpful aspect was the actionable reporting provided by OWASP Dependency-Check, which documented CVSS scores, affected software versions, and official National Vulnerability Database (NVD) remediation paths, allowing for targeted dependency upgrades and precise suppression rules where appropriate.

### Increasing Layers of Security & Future Mitigation
Security was implemented through a defense-in-depth approach across multiple layers:
- **Transport Layer Security:** Enforcing HTTPS with TLSv1.3 and strong encryption ciphers using an X.509 digital certificate generated via Java `keytool`.
- **Cryptographic Data Integrity:** Implementing SHA-256 cryptographic hashing to ensure financial data has not been altered or tampered with in transit or storage.
- **Dependency Hardening:** Updating outdated third-party libraries and configuring OWASP suppression controls to prevent the exploitation of known CVEs.

In future projects, I will use threat modeling (such as STRIDE), continuous integration vulnerability scanning, and the OWASP Top 10 framework during the design phase to identify attack vectors early and apply standard security design patterns (e.g., least privilege, input validation, output encoding, and strong cryptographic standards).

### Verifying Functionality & Security
To ensure the application remained fully functional after refactoring, I executed Maven unit and integration tests and validated API endpoints using local web requests over both HTTP and HTTPS. To verify that no new vulnerabilities or regressions were introduced during refactoring, I re-ran clean Maven builds with the OWASP Dependency-Check plugin (`mvn clean verify`) to inspect dependency trees, conducted manual code reviews for secure coding standards, and tested invalid input scenarios.

### Future Tools, Resources, and Best Practices
Key tools and resources that will be essential in future tasks include:
- **Static Analysis & Linters:** OWASP Dependency-Check, SonarQube, and SpotBugs for automated static code analysis.
- **Cryptographic Tools:** Java Cryptography Architecture (`java.security`, `MessageDigest`) and Java `keytool` for certificate and key store management.
- **Security Knowledge Bases:** NIST National Vulnerability Database (NVD), OWASP Secure Coding Practices, and Common Weakness Enumeration (CWE) guides.

### Showcasing Skills to Employers
This project demonstrates to prospective employers my ability to analyze an enterprise web application, identify security flaws through industry-standard automated tools, and execute concrete refactoring solutions. It showcases practical competencies in:
- Implementing Transport Layer Security (TLS/HTTPS) in Spring Boot microservices.
- Applying cryptographic hashing algorithms (SHA-256) for data integrity.
- Managing secure software lifecycles, identifying third-party risks, and creating formal technical documentation suitable for stakeholders and technical teams.
