# Security Remediation Plan – EcoDwell AI

## 1. Objective

This document provides recommended corrective actions for the security findings identified during the EcoDwell AI web application assessment.

The objective is to improve application security, strengthen browser-side protections and reduce unnecessary information exposure.

## 2. Remediation Priority

| Priority | Finding IDs | Recommended Action |
|---|---|---|
| High | F-01, F-02, F-03 | Address browser security configuration |
| Medium | F-08 | Review caching behaviour |
| Low | F-04, F-05, F-06 | Evaluate platform-level configuration |
| Informational | F-07, F-09 | Review and document platform behaviour |

*These are remediation priorities, not revised vulnerability severity ratings.*

---

## 3. Detailed Remediation Recommendations

### F-01: Missing Content Security Policy (CSP)

**Priority:** High

**Recommended Action:**

Implement a Content Security Policy header to restrict the resources that browsers can load.

Example starting policy (must be adapted and tested against the application's actual resource requirements):

```http
Content-Security-Policy-Report-Only: default-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'self';
```

**Implementation Steps:**

1. Identify all legitimate script, stylesheet, font, image and API sources.
2. Configure CSP in report-only mode.
3. Monitor policy violations.
4. Adjust the policy to avoid breaking legitimate application functionality.
5. Enable the enforced CSP header after validation.

**Validation:**

- Inspect response headers using browser developer tools.
- Verify CSP is present across application pages.
- Re-run OWASP ZAP and review the results.

---

### F-02: Missing Anti-Clickjacking Protection

**Priority:** High

**Recommended Action:**

Implement an anti-framing policy using either:

```http
X-Frame-Options: SAMEORIGIN
```

Or:

```http
Content-Security-Policy: frame-ancestors 'self';
```

**Implementation Steps:**

1. Determine whether the application needs to be embedded in other websites.
2. Configure the appropriate response header.
3. Verify that unauthorized external framing is blocked.
4. Check that legitimate application functionality remains unaffected.

**Validation:**

- Inspect HTTP response headers.
- Test embedding behaviour from an external origin.
- Re-run OWASP ZAP.

---

### F-03: Missing Subresource Integrity (SRI)

**Priority:** High

**Recommended Action:**

Evaluate self-hosting the Google Fonts resources or implementing SRI where stable resource hashes are available.

Example SRI implementation pattern:

```html
<link
  rel="stylesheet"
  href="RESOURCE_URL"
  integrity="SHA384_HASH"
  crossorigin="anonymous"
>
```

**Implementation Steps:**

1. Review externally loaded resources.
2. Determine whether the resource supports a stable integrity hash.
3. Consider downloading and self-hosting font files and associated stylesheets.
4. Implement integrity verification where technically appropriate.
5. Test font loading and application appearance.

**Validation:**

- Inspect the stylesheet link.
- Verify the integrity hash against the actual resource.
- Check browser console errors.
- Re-run OWASP ZAP.

---

### F-04: Exposed Cloudflare Diagnostic Endpoint

**Priority:** Low

**Recommended Action:**

Review whether public access to `/cdn-cgi/trace` is necessary.

**Implementation Steps:**

1. Inspect the endpoint response.
2. Confirm that it contains only expected Cloudflare diagnostic information.
3. Determine whether the exposed metadata presents an actual concern.
4. Consider platform-level restrictions if appropriate and supported.

**Validation:**

Revisit the endpoint and confirm the expected response behaviour.

**Note:** This is a standard Cloudflare endpoint. Restricting it is optional hardening rather than a mandatory application fix.

---

### F-05: Cookie Missing SameSite Attribute

**Priority:** Low

**Recommended Action:**

Review Cloudflare's cookie configuration and available platform controls.

For application-managed cookies, use an appropriate SameSite policy:

```http
Set-Cookie: example=value; Secure; HttpOnly; SameSite=Lax
```

**Implementation Steps:**

1. Identify application-managed cookies separately from Cloudflare-managed cookies.
2. Configure appropriate cookie attributes for application-managed cookies.
3. Review available Cloudflare configuration options for `__cf_bm`.
4. Avoid changing platform-managed cookies through unsupported application-side workarounds.

**Validation:**

Inspect cookie attributes in browser developer tools.

---

### F-06: Unix Timestamp Disclosure

**Priority:** Low

**Recommended Action:**

Review the timestamp embedded in the Cloudflare-managed cookie and confirm that it represents expected cookie metadata.

**Implementation Steps:**

1. Verify the cookie's origin.
2. Review relevant Cloudflare documentation.
3. Confirm that no application-sensitive information is included.
4. Document the observation if it is expected behaviour.

**Validation:**

Inspect subsequent cookie values and confirm the expected behaviour.

**Note:** No application-side modification is currently recommended.

---

### F-07: Loosely Scoped Cookie

**Priority:** Informational

**Recommended Action:**

Review whether the parent-domain cookie scope is necessary.

**Implementation Steps:**

1. Identify which service sets the cookie.
2. Determine whether the cookie is application-managed or platform-managed.
3. Restrict application-managed cookies to the required hostname where possible.
4. Review platform-level options for Cloudflare-managed cookies.

**Validation:**

Inspect the Domain attribute in browser developer tools.

---

### F-08: Cache-Control Configuration

**Priority:** Medium

**Recommended Action:**

Review cache behaviour for authenticated and user-specific responses.

For sensitive responses, consider:

```http
Cache-Control: no-store
```

For static, versioned assets, appropriate caching can remain enabled.

**Implementation Steps:**

1. Identify endpoints returning user-specific information.
2. Review their cache-control headers.
3. Apply appropriate caching restrictions to sensitive responses.
4. Preserve efficient caching for static assets.
5. Verify behaviour across relevant application routes.

**Validation:**

Inspect response headers and test browser caching behaviour.

---

### F-09: Session-Management Token Identified

**Priority:** Informational

**Recommended Action:**

No direct remediation is required based on the current finding.

**Implementation Steps:**

1. Confirm that the identified cookie belongs to Cloudflare.
2. Distinguish infrastructure cookies from application authentication tokens.
3. Review application session management independently if authenticated functionality is introduced or in scope.

**Validation:**

Document the cookie ownership and confirm that no separate application session vulnerability has been identified.

---

## 4. Remediation Tracking

Use the following table to track actual implementation progress.

| Finding | Status | Verification |
|---|---|---|
| F-01 – CSP | Pending | ZAP rescan |
| F-02 – Clickjacking | Pending | Header and framing test |
| F-03 – SRI | Pending | Resource integrity check |
| F-04 – Cloudflare Trace | Pending review | Endpoint inspection |
| F-05 – SameSite | Pending review | Cookie inspection |
| F-06 – Timestamp | Pending review | Cookie verification |
| F-07 – Cookie Scope | Pending review | Domain attribute inspection |
| F-08 – Cache-Control | Pending review | Response header inspection |
| F-09 – Session Token | No action identified | Cookie ownership verification |

*Statuses are initial tracking entries. Update them only after implementation or verification.*

---

## 5. Retesting Strategy

After implementing the applicable remediation measures:

1. Re-run OWASP ZAP against the HTTPS application.
2. Re-run Wapiti with the appropriate scan configuration.
3. Perform an authenticated assessment if authorized access is available.
4. Compare the new results with the original findings.
5. Verify whether the reported issues have been resolved.
6. Document any remaining findings and accepted risks.

The previously supplied Wapiti Level 2 report was an unrendered template. A valid Level 2 scan must be completed and exported before authenticated assessment coverage can be claimed.

---

## 6. Conclusion

The remediation strategy focuses on improving browser security controls, reviewing resource integrity and evaluating cookie and caching configurations.

CSP and anti-clickjacking protection are the primary application-hardening improvements. Other findings require consideration of their actual impact and whether they originate from the application or hosting infrastructure.

All remediation actions should be validated through subsequent testing before being marked as resolved.
