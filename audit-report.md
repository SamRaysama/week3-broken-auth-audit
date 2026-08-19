# Broken Auth Audit Report
## Student Name
Name:
## Lab Date
Wednesday, 12 August 2026
## Objective
Audit the broken authentication service, identify three authentication flaws, exploit
each flaw before patching, and document the evidence.
---
## Flaw 1: Weak JWT Secret
**Location in code:**

**What the flaw is:**

**Why it is exploitable:**

**Exploit command used:**

**Evidence screenshot:**

**Severity:**

**Planned patch:**

---
## Flaw 2: Missing Token Expiry
**Location in code:**

**What the flaw is:**

**Why it is exploitable:**

**Exploit command used:**

**Evidence screenshot:**

**Severity:**

**Planned patch:**

---
## Flaw 3: Logic Flaw in /validate Route
**Location in code:**

**What the flaw is:**

**Why it is exploitable:**

**Exploit command used:**

**Evidence screenshot:**

**Severity:**

**Planned patch:**# Broken Auth Audit Report
## Student Name
Name:
## Lab Date
Wednesday, 12 August 2026
## Objective
Audit the broken authentication service, identify three authentication flaws, exploit
each flaw before patching, and document the evidence.
---
## Flaw 1: Weak JWT Secret
**Location in code:**
`const JWT_SECRET = 'secret';`

**What the flaw is:**
The JWT signing secret is a weak dictionary word

**Why it is exploitable:**
Because the secret is guessable, a normal user token can be modified and re-signed as an admin token.

**Exploit command used:**
`curl.exe -i -H "Authorization: Bearer FORGED_ADMIN_TOKEN" "http://localhost:3002/admin/dashboard"`

**Evidence screenshot:**
Screenshot showing HTTP 200 OK and "dashboard":"welcome, administrator"
**Severity:**
High
**Planned patch:**
Replace the weak hardcoded secret with a strong secret loaded from an environment variable.
---
## Flaw 2: Missing Token Expiry
**Location in code:**
`const token = jwt.sign({ sub: user.id, username: user.username || username, role: user.role }, JWT_SECRET, { algorithm: 'HS256' });`

**What the flaw is:**
The `jwt.sign()` call does not include an `expiresIn` option, so tokens are issued without an `exp` (expiration) claim.

**Why it is exploitable:**
A token with no expiry remains valid indefinitely. If a token is ever leaked or stolen, it can be used forever with no way to force it to expire on its own.

**Exploit command used:**
`node -e "const jwt=require('jsonwebtoken'); console.log(JSON.stringify(jwt.decode(TOKEN), null, 2))"`

**Evidence screenshot:**
![Flaw 2 evidence - decoded payload with no exp claim](screenshots/flaw2-no-expiry.png)

**Severity:**
Medium–High

**Planned patch:**
Add an `expiresIn` option (e.g. `15m` or `1h`) to the `jwt.sign()` call so tokens expire automatically.
---
## Flaw 3: Logic Flaw in /validate Route
**Location in code:**
```js
jwt.verify(token, JWT_SECRET);
const requestedId = req.body.user_id;
const user = users[requestedId === 2 ? 'admin' : 'student'];
```
**What the flaw is:**
The route verifies that the JWT signature is valid, but then ignores the verified payload entirely. Instead of trusting the `sub`/`role` claims inside the token, it trusts a `user_id` value supplied directly in the request body.

**Why it is exploitable:**
Any authenticated user, even one with a legitimate, low-privilege token, can claim to be any other user simply by changing the `user_id` in the request body. The server never checks that the requested identity matches the token's actual owner.

**Exploit command used:**
`curl.exe -s -X POST "http://localhost:3002/validate" -H "Content-Type: application/json" -H "Authorization: Bearer STUDENT_TOKEN" --data-binary "@validate-body.json"` (with `{"user_id":2}` in the body)

**Evidence screenshot:**
![Flaw 3 evidence - validate returns admin identity for a student token](screenshots/flaw3-validate-logic.png)

**Severity:**
High
**Planned patch:**
Ignore any identity fields sent in the request body. Derive identity solely from the verified token payload (`payload.sub` / `payload.role`).