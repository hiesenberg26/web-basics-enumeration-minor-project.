# Web Basics & Enumeration — Minor Project

**Student Name:** Sai Kashik  
**College:** CVR College  
**Course:** Cyber Security  
**Submitted to:** Team Unlox  
**Submission format:** PDF report with supporting screenshots

---

## Scope, authorization and methodology

This project is for authorized educational use only. Active DNS brute-forcing and directory brute-forcing must be restricted to a domain or lab application owned by the student or covered by explicit written authorization. Passive techniques must also be limited to domains the student is authorized to research. Findings should be handled confidentially.

The recommended practice target for active content discovery is a local OWASP Juice Shop instance at `http://127.0.0.1:3000`. For subdomain enumeration, use only a student-owned domain or a domain explicitly assigned by the mentor. No target domain or scan results were supplied with the assignment file; therefore this report provides reproducible procedures, explanation, and result templates rather than invented findings.

## Abstract

The project covers the web request/response lifecycle, DNS resolution, HTTP and HTTPS, passive and active subdomain enumeration, directory/content discovery, and consolidation of reconnaissance findings. It uses browser Developer Tools and Burp Suite for HTTP analysis, Certificate Transparency and passive Subfinder sources for passive discovery, and tightly scoped active tools for an authorized lab. Evidence and observations must be added from the student's own work.

# Task 1 — Web Fundamentals Walkthrough

## 1.1 HTTP request and response

HTTP is an application-layer protocol used by clients and servers to exchange requests and responses. A browser request commonly includes a method, target URL, headers, and sometimes a body. The server returns a status code, response headers, and usually a response body.

HTTPS is HTTP carried over TLS. TLS provides encryption in transit, server authentication (when certificate validation succeeds), and integrity protection. HTTPS does not by itself prove that a website is trustworthy or free from vulnerabilities.

## 1.2 URL components

For the example URL `https://example.test:443/products?id=25`:

| Component | Example | Meaning |
|---|---|---|
| Scheme | `https` | Protocol scheme; HTTPS uses TLS. |
| Host | `example.test` | DNS name of the server. |
| Port | `443` | TCP port for HTTPS by convention. |
| Path | `/products` | Requested resource path. |
| Query string | `?id=25` | Parameters supplied in the URL. |

The example is illustrative. Replace it with the exact URL captured in your own authorized browsing session.

## 1.3 Capturing a request with browser Developer Tools

1. Open the chosen site or local lab application.
2. Open Developer Tools (usually F12) and select the **Network** tab.
3. Enable **Preserve log** if redirects are to be observed.
4. Reload the page.
5. Select the main document request and record its method, URL, request headers, status code, and response headers.
6. Capture a screenshot with secrets, session cookies, authorization headers, and personal information hidden.

Alternatively, use Burp Suite Proxy with the browser configured to use the Burp proxy. Only intercept traffic for your own session and authorized target. Do not publish session cookies or authentication tokens.

## 1.4 Request and response components

**Request method:** Common methods include GET (retrieve a representation), POST (submit data or request processing), PUT (create/replace a resource), PATCH (partial modification), and DELETE (request removal). The method observed must be copied from the capture.

**Request URL:** Record the full URL and identify scheme, host, port, path, and query string.

**Request headers:** Examples include `Host` (HTTP/1.1 authority), `User-Agent` (client identification string), `Accept` (acceptable response media types), and `Cookie` (cookies sent by the browser). Record only the headers actually present.

**Response status:** The status code indicates the outcome category. For example, 200 means success, 301/302 indicates redirection, 403 means the server understood but refuses the request, and 404 means the requested resource was not found.

**Response headers:** `Content-Type` describes the media type of the response body. `Set-Cookie` instructs the browser to store a cookie and may include attributes such as `Secure`, `HttpOnly`, and `SameSite`. Other headers may include `Cache-Control`, `Location`, or security-related headers. Explain two headers actually observed in your capture.

## 1.5 DNS resolution and where it fits

Before connecting to a hostname, the client needs an IP address. The browser/operating system may first check browser and operating-system caches and local configuration. If no usable cached answer exists, a DNS resolver is queried. The resolver may answer from its cache or perform recursive lookups through the DNS hierarchy. The returned address is then used to establish a connection to the server. For HTTPS, TLS negotiation occurs before the encrypted HTTP exchange.

DNS resolution is not itself an HTTP request to the website. It is a separate name-resolution process.

## 1.6 Redirect observation

A redirect is commonly represented by a 3xx status and a `Location` response header. A browser may then issue a follow-up request to the destination. Typical reasons include HTTP-to-HTTPS upgrades, canonical-host redirects, moved resources, or login flows.

**Your captured redirect:** [ENTER status code, source URL, Location value, and observed reason.]  
**Evidence:** [ADD screenshot showing redirect chain.]

# Task 2 — Passive Subdomain Enumeration

## 2.1 Definition

Passive subdomain enumeration collects names from third-party datasets without directly probing the target's DNS infrastructure or web servers. Examples include Certificate Transparency (CT) logs, passive DNS datasets, search-engine indexes, and passive-only enumeration services.

The assignment specifically requires CT logs, a passive-only Subfinder run, and a search-engine technique. Keep a record of the source associated with each hostname and deduplicate the merged list.

## 2.2 Certificate Transparency

CT logs are publicly auditable records of issued TLS certificates. Certificate names can reveal hostnames that appear in certificate subject or Subject Alternative Name fields. A certificate entry does not prove that the hostname is currently live or accessible.

Procedure:
1. Confirm the target domain is yours or explicitly authorized for passive research.
2. Search the domain in a CT log interface such as `crt.sh`.
3. Export or record the returned hostnames.
4. Normalize case and remove duplicates.
5. Mark the source as CT and note the lookup date.

## 2.3 Subfinder passive mode

Use Subfinder in passive mode only and do not add active DNS brute-force or resolution steps to this task. Example command template:

```bash
subfinder -d YOUR_AUTHORIZED_DOMAIN -silent
```

Record the exact version, command, date, and output. Passive sources may have API-key requirements and coverage varies.

## 2.4 Search-engine technique

A search query such as `site:example.test` can reveal indexed pages and hostnames. Use only an authorized domain. Search engines may return incomplete or stale information; absence from results does not prove a hostname does not exist.

## 2.5 Consolidation and zero-direct-contact statement

Merge CT, passive Subfinder, and search-engine results into one normalized, deduplicated list. Record the source(s) for each name.

**Zero-direct-contact note:** Complete this statement only after verifying your actual workflow: “For Task 2, I used only the listed third-party passive sources and did not send DNS brute-force, HTTP, or other direct probes to the target infrastructure.” Do not claim this if any direct probing occurred.

**Results:** [ADD HOSTNAME / SOURCE / DATE TABLE FROM YOUR AUTHORIZED DOMAIN.]

# Task 3 — Active Subdomain Enumeration and Validation

## 3.1 Definition and risk

Active subdomain enumeration sends queries to DNS infrastructure to test candidate names. It can reveal names absent from passive datasets, but it creates traffic that may be logged, rate-limited, or detected. It must only be performed within written scope and at a reasonable rate.

## 3.2 Authorized active DNS brute-force

Use the mentor-assigned domain only if written authorization explicitly includes DNS brute-forcing. Otherwise, do not run this step against a public domain. A Gobuster DNS command template is:

```bash
gobuster dns -d YOUR_AUTHORIZED_DOMAIN -w YOUR_APPROVED_WORDLIST -t 5
```

Use a small approved thread count and follow any rate limits in the authorization. Save the command and output. The command is a template, not a request to scan an arbitrary domain.

## 3.3 Validation

For each candidate, use an approved resolver or the lab's DNS configuration to check whether it resolves. Then, only if HTTP validation is within scope, check whether a web service responds and record its status. DNS resolution alone does not mean a web server is running. A web status alone does not establish that the service is vulnerable.

Record:
- Candidate hostname.
- DNS result (A/AAAA/CNAME or no answer).
- HTTP/HTTPS status, if authorized and tested.
- Timestamp and validation method.
- Whether it was passive-only, active-only, or found by both.

## 3.4 Comparison

| Category | Meaning | Your results |
|---|---|---|
| Passive-only | Appeared in passive sources but not active results. | [COUNT / LIST] |
| Active-only | Found by active enumeration but absent from passive sources. | [COUNT / LIST] |
| Found in both | Appeared in both sets. | [COUNT / LIST] |

**Noise/detectability reflection:** Passive collection generally produces no direct traffic to the target, while active DNS brute-forcing sends many queries and is more likely to be logged or detected. The active method may discover additional names, but it increases operational noise and must be carefully scoped.

# Task 4 — Directory and Content Discovery: Active and Passive

## 4.1 Target selection

The supplied brief suggests DVWA, OWASP Juice Shop, or another authorized lab application. Use a local instance such as `http://127.0.0.1:3000` for active directory discovery. Do not run directory brute-forcing against an unrelated public website.

## 4.2 Active content discovery

Gobuster directory mode sends HTTP requests for candidate paths. Example for a locally running Juice Shop:

```bash
gobuster dir -u http://127.0.0.1:3000 -w YOUR_LOCAL_WORDLIST -t 5
```

Use a modest thread count. Save the output and record the exact wordlist and tool version. If the application is not running locally, start and verify it before testing. Do not broaden the target from localhost to a public hostname.

## 4.3 HTTP status code interpretation

| Status | General meaning | Recon interpretation |
|---|---|---|
| 200 | OK | The request succeeded; inspect the returned content manually. |
| 301/302 | Redirect | The path redirects; record the `Location` destination. |
| 403 | Forbidden | The server refuses access; it does not prove the resource is sensitive or exploitable. |
| 404 | Not Found | The server did not find the requested resource. |
| 401 | Unauthorized | Authentication is required or credentials were not accepted. |

A discovered path is not automatically a vulnerability. Follow up only within scope and use manual review to understand its purpose and access controls.

## 4.4 Passive content discovery

**Wayback Machine:** Search the authorized lab/domain in the Internet Archive to identify historical URLs. Archived URLs may be stale, removed, or no longer accessible.

**robots.txt:** Check `https://AUTHORIZED_HOST/robots.txt` only for an authorized target, or `http://127.0.0.1:3000/robots.txt` for the local lab. The file may list paths that crawlers are asked to avoid. It is not an access-control mechanism and does not mean the listed paths are secret or vulnerable.

## 4.5 Combined content map

| Path/URL | Discovery source | Status | Notes / follow-up |
|---|---|---|---|
| [PATH] | Active Gobuster / Wayback / robots.txt | [CODE] | [OBSERVATION] |
| [PATH] | [SOURCE] | [CODE or N/A] | [OBSERVATION] |

Flag for manual review only where the evidence justifies it, such as an unexpected exposed administrative interface or a publicly accessible backup file. Do not attempt access beyond the authorization.

# Task 5 — Consolidated Reconnaissance Report

## 5.1 Attack-surface summary

This section consolidates the student's own results from Tasks 1–4. Do not estimate or invent totals.

| Metric | Result |
|---|---|
| Authorized target/domain | [ENTER] |
| Passive subdomains | [COUNT] |
| Active subdomains | [COUNT] |
| Unique subdomains after deduplication | [COUNT] |
| Active-only subdomains | [COUNT] |
| Passive-only subdomains | [COUNT] |
| Subdomains found in both | [COUNT] |
| Unique content paths/endpoints | [COUNT] |
| HTTP request/response captured | [YES/NO; EVIDENCE REF] |
| Redirect observed | [STATUS AND REASON] |

## 5.2 Findings worth reviewing

For each candidate, explain why it merits manual review, what evidence supports that assessment, and what safe next step is permitted by the scope.

| Finding | Evidence | Reason for prioritization | Safe next step |
|---|---|---|---|
| [HOST/PATH] | [SOURCE/STATUS] | [RATIONALE] | [AUTHORIZED MANUAL REVIEW] |

## 5.3 How HTTP and DNS underpin reconnaissance

DNS maps hostnames to network addresses and supports subdomain discovery and validation. HTTP methods, paths, headers, status codes, and redirects describe how a web application exposes resources and responds to clients. HTTPS adds TLS protection to the HTTP exchange. Reconnaissance combines these foundations to build an evidence-based map of authorized hosts and content.

## 5.4 Prioritized next steps

1. Confirm scope, authorization, and the allowed testing window.
2. Review passive findings and remove duplicates or stale names.
3. Validate only the approved candidate hosts at the permitted rate.
4. Review discovered paths manually within the lab or authorized scope.
5. Record evidence, impact, uncertainty, and recommended remediation.
6. Store results securely and remove secrets from screenshots and repository history.

## 5.5 Most effective technique

[Explain which technique was most useful in your actual work. Compare the amount and quality of results, time required, noise, and confidence. Do not select a “most effective” method without actual results.]

# Conclusion

This project demonstrates the relationship between DNS, HTTP/HTTPS, and web reconnaissance. Passive sources can provide host and content clues with limited direct interaction, while active enumeration can validate candidate names and discover additional resources but creates traffic and requires explicit authorization. Combining both approaches with careful HTTP analysis, evidence capture, and responsible documentation produces a more useful view of an application's authorized attack surface.

# Appendix — Evidence checklist

- [ ] Task 1: Browser DevTools/Burp request and response capture.
- [ ] Task 1: URL components, request headers, status and at least two response headers annotated.
- [ ] Task 1: DNS explanation and observed redirect chain.
- [ ] Task 2: CT log results with source and date.
- [ ] Task 2: Subfinder passive-only command/output.
- [ ] Task 2: Search-engine query/results.
- [ ] Task 2: Deduplicated hostname list and truthful zero-direct-contact note.
- [ ] Task 3: Authorization/scope reference for active DNS enumeration.
- [ ] Task 3: Gobuster DNS command/output and validation results.
- [ ] Task 3: Passive-only vs active-only vs found-in-both comparison.
- [ ] Task 4: Local lab URL and Gobuster directory output with status codes.
- [ ] Task 4: Wayback Machine and robots.txt findings.
- [ ] Task 4: Combined content map.
- [ ] Task 5: Attack-surface summary, prioritized next steps, and reflection.
- [ ] Final review: remove secrets, redact cookies/tokens, replace all placeholders, and export final PDF.
