# Api Reports Reports

## File: README.md

```
# API Vulnerabilities

Repository containing structured documentation on major API vulnerability classes including BOLA, broken authentication, excessive data exposure, lack of rate limiting, mass assignment, API SSRF, and more.

## Structure
- `README.md` — overview
- `docs/api_vulnerabilities.md` — detailed vulnerability documentation

```

## File: docs/api_vulnerabilities.md

```
# API Vulnerabilities

## BOLA — Broken Object Level Authorization
BOLA occurs when APIs expose object identifiers without enforcing proper authorization checks. Attackers can alter IDs to access other users’ resources.

### Example
```
GET /api/v1/orders/9822
```

### Remediation
- Enforce object-level authorization
- Use non‑guessable identifiers
- Implement deny‑by‑default access controls

---

## Broken Authentication
Weak session/token handling enables account takeover or abuse.

### Example
Weak JWT:
```
eyJhbGciOiJub25lIn0.eyJ1c2VySWQiOjF9.
```

### Remediation
- Strong token validation
- MFA
- Token expiry and rotation

---

## Excessive Data Exposure
Backend returns full objects and frontend filters them, exposing sensitive data.

### Remediation
- Filter fields server‑side
- Avoid returning ORM objects directly

---

## Lack of Rate Limiting
APIs without throttling allow credential stuffing, abuse, and DoS.

### Remediation
- Per‑IP and per‑user rate limits
- CAPTCHA for authentication endpoints

---

## Broken Function Level Authorization
Attackers invoke admin‑only or privileged functions by modifying endpoints or HTTP methods.

### Remediation
- Strict RBAC
- Verify privileges per function

---

## Mass Assignment
Automatic binding updates sensitive fields when attacker sends additional parameters.

### Example
```json
{
  "email": "attacker@mail.com",
  "isAdmin": true
}
```

### Remediation
- Use field allow‑lists
- Disable auto‑binding

---

## Security Misconfiguration
Common issues include exposed documentation, debug mode enabled, CORS not restricted, or missing TLS.

### Remediation
- Disable debug mode
- Enforce TLS
- Restrict Swagger/OpenAPI access

---

## Injection Through APIs
APIs vulnerable to SQLi, NoSQLi, command injection, or header injection.

### Examples
SQLi:
```
GET /api/v1/search?q=' OR '1'='1
```

### Remediation
- Parameterized queries
- Strict input validation

---

## Improper Asset Management
Old API versions remain publicly accessible and unmaintained.

### Remediation
- Track and version all APIs
- Remove deprecated endpoints

---

## API‑Specific SSRF
APIs that fetch URLs can be abused to access internal infrastructure.

### Example
```json
{
  "url": "http://169.254.169.254/latest/meta-data/"
}
```

### Remediation
- Validate external URLs
- Block internal IP ranges
- Restrict outbound traffic

---

# End of Document

```

