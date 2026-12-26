# EcoDwell AI – Web Application Security Assessment

## 1. Project Overview

A security assessment of EcoDwell AI, a sustainable living web application, conducted to identify potential security weaknesses, evaluate security configurations, and recommend remediation measures.

**Target:** https://ecodwell-ai.lovable.app/

## 2. Assessment Details

| Parameter | Details |
|---|---|
| Assessment Type | Web Application Security Assessment |
| Date | 22 September 2026 |
| Tools | OWASP ZAP 2.17.0, Wapiti 3.2.4 |
| Pages Crawled | 49 |
| Total Findings | 9 |
| Overall Risk | Low-Medium |

## 3. Security Findings

The assessment identified the following issues:

- Missing Content Security Policy (CSP)
- Missing anti-clickjacking protection
- Missing Subresource Integrity (SRI)
- Exposed Cloudflare diagnostic endpoint
- Cookie security configuration concerns
- Cache-control configuration concerns

Findings were classified into Medium, Low and Informational severity levels.

## 4. Methodology

- Automated crawling and security scanning.
- HTTP and HTTPS security configuration analysis.
- Vulnerability identification using OWASP ZAP and Wapiti.
- Manual review of HTTP evidence.
- Risk classification and remediation recommendations.

## 5. Key Observations

No Critical or High-severity vulnerabilities were identified by the assessment tools. Several security-hardening improvements were recommended.

## 6. Report

See the complete security assessment report:

**[EcoLife AI Security Assessment Report]([Assessment-Report.pdf](https://github.com/KhushalGhanekar/Cybersecurity-Assessment-Portfolio/blob/main/Web-Application-Security/EcoDwell-AI/EcoLife_AI_Security_Assessment_Report.pdf))**

## 7. Disclaimer

This assessment was conducted on the specified application. The findings represent the results of the testing performed and do not guarantee the absence of vulnerabilities. This was an automated and evidence-reviewed assessment, not a comprehensive penetration test.
