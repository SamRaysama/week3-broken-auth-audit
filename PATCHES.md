## Patch 1: Strong JWT Secret

**What changed:**
Replaced the hardcoded weak secret `'secret'` with a strong, randomly generated secret using `require('crypto').randomBytes(32).toString('hex')`, optionally loaded from an environment variable.

**Why it changed:**
The original secret was a guessable dictionary word, allowing anyone to re-sign a modified token (e.g. escalating role from user to admin) using jwt.io.

**Test performed:**
Re-sent the previously forged admin token (signed with the old weak secret) to `/admin/dashboard`.

**Result:**
The server rejected the token with `401 Unauthorized` and `{"error":"invalid"}`, proving the old weak-secret exploit no longer works.