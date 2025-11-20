# Cache Poisoning Reports Reports

## File: README.md

```
# Cache Poisoning Vulnerabilities

This repository contains documentation and remediation guidance for cache poisoning attacks against CDNs and reverse proxies (Cloudflare, Akamai, Varnish, Fastly, CloudFront).  
Use this material for defensive research, incident response playbooks, and security training.

## Structure
- `README.md` — repository overview and quick links.
- `docs/cache_poisoning.md` — detailed write-up (attack flows, examples, detection, remediation).

```

## File: docs/cache_poisoning.md

```
# Cache Poisoning Vulnerabilities

## Overview
Cache poisoning vulnerabilities occur when a CDN or reverse proxy (Cloudflare, Akamai, Varnish, Fastly, CloudFront) caches manipulated responses supplied by an attacker.  
This results in:

- Defacement  
- Stored XSS  
- DoS (403/404/blank cached pages)  
- Redirects to attacker sites  
- Sensitive data leakage  

---

## Web Cache Poisoning

### Overview
Occurs when user-controlled headers or parameters influence the backend response, but the CDN does **not** include them in the cache key.

Common unkeyed inputs:
- `X-Forwarded-Host`
- `X-Forwarded-Scheme`
- `Origin`
- `Authorization`
- `X-HTTP-Method-Override`

### Attack Flow
1. Identify if the endpoint is cacheable (`Cache: HIT`, `CF-Cache-Status: HIT`).  
2. Test which headers/parameters the CDN ignores.  
3. Inject malicious values into these unkeyed inputs.  
4. Backend responds with modified content.  
5. CDN caches the poisoning response.  
6. All users receive the malicious cached page.

### Example
```
GET /js/app.js HTTP/1.1
Host: victim.com
X-Forwarded-Host: attacker.com
```

### Impact
- Stored XSS  
- UI breakage  
- Redirects  

### Remediation
- Include all untrusted headers in cache key  
- Strip untrusted headers before backend  
- Disable caching on dynamic endpoints  

---

## Cache Deception

### Overview
Cache deception abuses “fake static files” to trick CDNs into caching sensitive authenticated responses.

### Attack Flow
1. Victim visits authenticated page.  
2. Attacker appends `.css`, `.js`, `.png` to a dynamic endpoint.  
3. CDN treats it as static → cacheable.  
4. Server still returns private data.  
5. Cached private response becomes public.

### Example
```
GET /account/settings/style.css
```

### Impact
- Private data leakage  
- Exposure of PII and account settings  

### Remediation
- Disable caching on all authenticated pages  
- Use strict routing rules for file extensions  

---

## Host Header-Based Cache Poisoning

### Overview
Backends often generate absolute URLs or asset links using the `Host` or `X-Forwarded-Host` header.  
If CDN does **not** use these headers in its cache key, attackers can poison cached responses.

### Attack Flow
1. Attacker sends request with modified Host/XFH header.  
2. Backend uses attacker-controlled host value in response.  
3. CDN caches the attacker-influenced content.  
4. All users receive poisoned pages/scripts.

### Example
```
GET /login HTTP/1.1
Host: victim.com
X-Forwarded-Host: attacker.com
```

Backend reflects:
```
<script src="http://attacker.com/login.js"></script>
```

### Impact
- Stored XSS  
- Phishing redirects  
- Malicious JS injection  

### Remediation
- Do NOT trust Host / X-Forwarded-Host  
- Validate allowed hostnames  
- Add Host to cache key (if necessary)  

---

## Detection & Monitoring Suggestions
- Compare cached vs origin responses regularly (CI tests).  
- Monitor CF-Cache-Status / X-Cache headers for unexpected HITs.  
- Log and alert on requests that include suspicious headers like `X-Forwarded-Host`.  
- Use integrity checks (hashes) for critical static assets.

---

## Incident Response Playbook (high-level)
1. Identify poisoned keys (cache URLs, headers).  
2. Purge affected edge caches (Cloudflare purge, Fastly/CloudFront invalidation).  
3. Rotate any exposed assets or credentials if leakage suspected.  
4. Harden backend: sanitize header usage, include headers in cache key, or disable caching.  
5. Monitor for re-poisoning and implement rate limits / WAF rules.

---

## References & Further Reading
- OWASP: Cache Poisoning resources  
- Vendor docs: Cloudflare, Fastly, Akamai cache key docs

---

```

