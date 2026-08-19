\# Broken Auth Audit Lab



Security audit of a deliberately vulnerable Node.js/Express authentication service, built for the iHifix Cybersecurity Wednesday lab. The service runs on `http://localhost:3002`.



\## Objective



Act as a security auditor: inspect the code, identify authentication weaknesses, exploit each one to prove it's real, then patch and re-verify.



\## Vulnerabilities Found \& Fixed



1\. \*\*Weak JWT Signing Secret\*\* — hardcoded, guessable secret allowed forging admin tokens. Fixed with a strong random secret.

2\. \*\*Missing Token Expiry\*\* — issued tokens never expired. Fixed by adding `expiresIn: '1h'`.

3\. \*\*`/validate` Logic Flaw\*\* — endpoint trusted client-supplied `user\_id` instead of the verified token payload, letting any user claim to be admin. Fixed to trust only `payload.sub` / `payload.role`.



\## Files



\- `server.js` — patched authentication service

\- `audit-report.md` — full write-up of each flaw with pre-patch exploit evidence

\- `PATCHES.md` — what changed, why, and post-patch verification for each fix

\- `\*.png` — screenshots of exploits and verified patches



\## Running Locally



```bash

pnpm install

node server.js

```

