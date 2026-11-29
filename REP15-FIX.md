# REP-15 FIX — wreck-worker `Uint8Array.set(string)` entropy collapse

**Status: FIXED, tested, committed.** Commit `d003e52` (branch
`pipe-wave/ci-repair`, wreck tree) — 2 files changed, 147 insertions,
6 deletions. Evidence for the defect: WRECK-MERGE-DESIGN.md §1.5.

## 1. Before-evidence

Pre-fix code (`wreck-worker/src/worker.js`, `initAuthorityKey`):

```js
const raw = env.GOVERNOR_KEY; // Uint8Array secret bytes; never logged
...
const ptr = w.wreck_alloc(raw.length);
new Uint8Array(w.memory.buffer, ptr, raw.length).set(raw);
```

The "Uint8Array" shape was asserted only in that comment. Cloudflare
secrets arrive as **strings**, and `TypedArray.set(string)` coerces each
character via `ToNumber`: digits → 0–9, everything else → NaN → 0.

Reproduction (drives the real exported `initAuthorityKey` with a mock
WASM host; script preserved at `rep15-repro.mjs` in this directory).
Input: a representative 32-byte HMAC key in its operator-facing string
form, 64 hex chars
(`9f86d081…b0f00a08`):

```
secret shape:            string, 64 hex chars (Cloudflare secret)
intended key bytes:       9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08
installed key bytes:      09000806000008010808040007000605090002000000000000050500000001050003000004000100020000000802020000010500060001050000000000000008
installed length:         64 (string length, not key length)
byte distribution:        {"0":34,"1":5,"2":4,"3":1,"4":2,"5":6,"6":3,"7":1,"8":6,"9":2}
zero bytes:               34/64
distinct byte values:     10
matches intended key:     false
```

A 256-bit authority key collapsed to 64 bytes over the alphabet
{0..9} — 34 of them zero — and even the length was wrong (64 installed
where 32 were intended). This is the key that seals every governor
decision. Exactly 2 `GOVERNOR_KEY` references existed in the tree and
no test exercised a string secret, which is how it survived a green
suite.

## 2. The fix

`initAuthorityKey` now passes the secret through a new
`decodeAuthorityKey()` and **fails closed** on any unexpected shape:

- `Uint8Array` / `ArrayBuffer` → used as-is.
- **string → must be HEX** (even length, hex characters only) and is
  decoded to the intended key bytes.
- Anything else (number, plain array, object, null, undefined, empty
  or malformed string) → loud `Error`, nothing installed.

**Declared encoding: hex.** Why: the key is arbitrary bytes (the WASM
side accepts 1–256 bytes as an HMAC key), so the operator must express
it as a string in the Cloudflare secret. Hex is the only candidate
whose grammar is strict and unambiguous — even length, a 16-character
alphabet, no padding or alphabet variants (base64 has standard vs
URL-safe forms and padding ambiguity, and its larger accepted alphabet
weakens the fail-closed surface). Any deviation from hex is detectable
and rejected. If the deployed secret was stored in any other form, the
worker now refuses to start with an explicit message instead of
silently installing a collapsed key — the operator re-sets it as hex.

The full diff is commit `d003e52`; the changed hunk is the new
`decodeAuthorityKey` (+35 lines) and `initAuthorityKey` rewritten to
allocate/copy/install the decoded bytes, plus the env-binding comment
updated to declare the encoding.

## 3. Regression tests

New file `wreck-worker/src/authority-key.test.js` — 11 tests, all
passing, each asserting nothing is installed on rejection:

- hex string (lower- and uppercase) installs the exact intended
  32 bytes — the pre-fix reproduction, inverted: the same input that
  collapsed pre-fix now yields `matches intended key: true`
  (post-fix repro output: 32 bytes installed, 30 distinct byte values,
  0 zero bytes).
- `Uint8Array` and `ArrayBuffer` secrets install as-is.
- Garbage string, non-hex characters, odd-length hex, empty string →
  throw.
- Number, plain array (which pre-fix `.set()` accepted silently),
  null, undefined, object → throw.

## 4. Test results (verbatim counts)

Worker JS suite (`node --test`, node v24.22.1):

```
baseline (pre-fix):  tests 87   pass 87   fail 0
post-fix:            tests 98   pass 98   fail 0     (87 existing + 11 new)
```

Rust side, under systemd (unit `rep15-rust2`, log
`rep15-rust-tests.log` in this directory), `CARGO_RC=0`:

```
wreck-governor unittests:  19 passed; 0 failed
wreck-wasm unittests:      29 passed; 0 failed
doc-tests:                  0 passed; 0 failed
```

No Rust code was changed; these confirm the key consumer's contract
(non-empty, ≤256 bytes, fail-closed when uninstalled) is untouched.

## 5. What remains UNKNOWN

**Whether the DEPLOYED Cloudflare `GOVERNOR_KEY` secret is actually a
string cannot be established from local source** — there is no
wrangler secret configuration in the tree. Two cases:

- If the deployed secret is a hex string of the intended key bytes,
  the pre-fix worker has been sealing with the collapsed key, and this
  fix changes the effective key at next deploy — historical receipts
  sealed under the collapsed key will not verify against the corrected
  key. That consequence needs an operator decision before deploy.
- If it was set some other way (byte secret via a different binding
  path, or a non-hex string), the fixed worker either works unchanged
  (byte shapes) or refuses to start loudly (non-hex string).

Either way, the fix makes both shapes safe: correct bytes in, or a
loud refusal — never a silent coercion. **Verifying the deployed
secret's actual shape is the operator's Cloudflare dashboard action,
not something this lane can or did check.**
