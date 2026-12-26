# Security Assessment Findings – EcoDwell AI

## 1. Assessment Overview

| Parameter | Details |
|---|---|
| Target | https://ecodwell-ai.lovable.app/ |
| Assessment Date | 22 September 2026 |
| Tools | OWASP ZAP 2.17.0, Wapiti 3.2.4 |
| Pages Crawled | 49 |
| Total Distinct Findings | 9 |
| Overall Risk Rating | Low-Medium |

## 2. Findings Summary

| ID | Security Finding | Severity | Tool |
|---|---|---|---|
| F-01 | Missing Content Security Policy (CSP) | Medium | ZAP, Wapiti |
| F-02 | Missing Anti-Clickjacking Protection | Medium | ZAP, Wapiti |
| F-03 | Missing Subresource Integrity (SRI) | Medium | ZAP |
| F-04 | Exposed Cloudflare Diagnostic Endpoint | Low | Wapiti |
| F-05 | Cookie Missing SameSite Attribute | Low | ZAP |
| F-06 | Unix Timestamp Disclosure | Low | ZAP |
| F-07 | Loosely Scoped Cookie | Informational | ZAP |
| F-08 | Cache-Control Configuration Review | Informational | ZAP |
| F-09 | Session-Management Token Identified | Informational | ZAP |

---

## 3. Detailed Findings

### F-01: Content Security Policy (CSP) Header Not Set

**Severity:** Medium  
**Confidence:** High  
**Detected By:** OWASP ZAP and Wapiti

**Evidence:**
The HTTP responses for the root page did not contain a Content-Security-Policy header over HTTP and HTTPS.

**Potential Impact:**
Without CSP, the browser lacks an additional security layer restricting the sources from which scripts, stylesheets, images and other resources can load. This can increase the potential impact of certain injection attacks.

**Observation:**
Both scanning tools independently identified this missing security header.

**Affected Location:** All assessed pages.

---

### F-02: Missing Anti-Clickjacking Protection

**Severity:** Medium  
**Confidence:** High / Medium  
**Detected By:** OWASP ZAP and Wapiti

**Evidence:**
The X-Frame-Options header was not present, and no CSP frame-ancestors directive was identified.

**Potential Impact:**
An attacker could potentially embed the application within a malicious webpage and attempt to trick users into interacting with hidden or disguised interface elements.

**Affected Location:** Application pages.

---

### F-03: Missing Subresource Integrity (SRI)

**Severity:** Medium  
**Confidence:** High  
**Detected By:** OWASP ZAP

**Evidence:**
An externally hosted Google Fonts stylesheet was loaded without an integrity attribute.

**Potential Impact:**
The browser does not independently verify the resource against a predefined integrity hash. This reduces protection against unexpected changes to the externally hosted resource.

**Affected Location:** Google Fonts stylesheet link.

**Observation:**
Google Fonts uses dynamically served CSS, so implementing SRI may require evaluating a self-hosted font solution.

---

### F-04: Cloudflare Diagnostic Endpoint Exposed

**Severity:** Low  
**Confidence:** Medium  
**Detected By:** Wapiti

**Evidence:**
The endpoint `/cdn-cgi/trace` returned Cloudflare diagnostic information.

**Potential Impact:**
The response exposes connection-related metadata such as IP information, TLS version, Cloudflare data centre identifier and timestamp.

**Observation:**
This is a standard Cloudflare diagnostic endpoint and not necessarily an application vulnerability. The severity was assessed as Low rather than treating the scanner's generic detection as a confirmed sensitive-data exposure.

**Affected Location:** `/cdn-cgi/trace`

---

### F-05: Cookie Missing SameSite Attribute

**Severity:** Low  
**Confidence:** Medium  
**Detected By:** OWASP ZAP

**Evidence:**
The Cloudflare-managed `__cf_bm` cookie was identified without an explicit SameSite attribute.

**Potential Impact:**
The absence of an explicit SameSite policy can affect how browsers handle the cookie in cross-site contexts.

**Observation:**
The cookie is managed by Cloudflare rather than directly by the application.

---

### F-06: Unix Timestamp Disclosure

**Severity:** Low  
**Confidence:** Low  
**Detected By:** OWASP ZAP

**Evidence:**
A Unix timestamp was identified within the `__cf_bm` cookie value.

**Potential Impact:**
The timestamp reveals limited timing metadata associated with cookie issuance.

**Observation:**
The timestamp relates to Cloudflare's cookie mechanism and does not establish exposure of sensitive application data.

---

### F-07: Loosely Scoped Cookie

**Severity:** Informational  
**Confidence:** Low  
**Detected By:** OWASP ZAP

**Evidence:**
A cookie was observed with its Domain attribute set to `lovable.app` rather than being restricted to the specific application hostname.

**Potential Impact:**
A parent-domain-scoped cookie may be accessible to other eligible subdomains, depending on the cookie configuration and browser rules.

**Observation:**
This behaviour is associated with the shared hosting domain and may require platform-level configuration.

---

### F-08: Cache-Control Directives Worth Re-examining

**Severity:** Informational  
**Confidence:** Low  
**Detected By:** OWASP ZAP

**Evidence:**
Some responses did not contain explicit `no-store` or `no-cache` directives.

**Potential Impact:**
If user-specific or sensitive responses are cached inappropriately, information could potentially remain available in browser or intermediary caches.

**Observation:**
Caching is generally acceptable for static assets. The concern requires further investigation of authenticated and user-specific responses.

---

### F-09: Session-Management Token Identified

**Severity:** Informational  
**Confidence:** Medium  
**Detected By:** OWASP ZAP

**Evidence:**
OWASP ZAP classified the `__cf_bm` cookie as a potential session-management token based on its header characteristics.

**Potential Impact:**
No independent session-management vulnerability was established by this classification.

**Observation:**
This is an informational scanner classification, not a confirmed application vulnerability. No application-side remediation was identified as necessary.

---

## 4. Positive Security Observations

The assessment also identified the following positive security configurations:

- No SQL Injection, XSS, CSRF, command execution, path traversal or file-upload vulnerabilities were detected by either tool across the 49 crawled pages.
- HSTS was correctly configured.
- X-Content-Type-Options: `nosniff` was present.
- Referrer-Policy: `strict-origin-when-cross-origin` was present.
- The application was served through HTTPS-capable infrastructure with Cloudflare protection.

**Important:** These observations are limited to the tested scope and do not establish that the application is free from these vulnerabilities.

---

## 5. Assessment Limitations

- Testing was conducted using automated scanning and manual review of collected HTTP evidence.
- The assessment covered 49 crawled pages.
- The underlying Cloudflare and Lovable hosting infrastructure was outside the assessment scope.
- No comprehensive manual penetration test was performed.
- The supplied Wapiti Level 2 report contained an unrendered template without usable scan results.
- Authenticated application areas were not covered by a successful Level 2 assessment.

## 6. Conclusion

The assessment identified nine distinct findings, with no Critical or High-severity vulnerabilities reported by the tools.

The primary improvement areas are browser security headers, external resource integrity and cookie/cache configuration.

The findings should be addressed according to their severity, application relevance and ownership of the affected infrastructure.

Refer to [Remediation.md](Remediation.md) for recommended corrective actions and validation steps.
