> **Moved.** This guard is now `veil` in [appsec-gates](https://github.com/Unskilled0ne/appsec-gates), alongside the other application-security guards and an AST scanner. This repository is archived.

# veil

**Generic errors to clients, detail to the server log — error information leakage proven blocked both ways in CI.**

A handler that returns the raw exception (or a stack trace) hands an attacker a
map of your internals: database DSNs, file paths, SQL, library versions — even
credentials embedded in a connection error. `veil` returns a generic message
plus a correlation id and keeps the real detail server-side, and proves both
directions on every push.

```
client_response_unsafe(exc)                 ─► {"error": "…postgres://admin:s3cret@db…"}  → LEAK (the risk)
client_response(exc, log_sink)               ─► {"error": "An internal error occurred.",
                                                 "reference": "<id>"}                       → GENERIC
log_sink[0]                                   ─► "[<id>] RuntimeError: …postgres://…"        → detail, server-side only
two errors                                    ─► distinct references                          → correlatable
```

## How it works

[`veil.py`](veil.py):

- **`client_response(exc, log_sink)`** — generates a random `reference`, appends
  the full `type: message` detail (what operators need) to the server log keyed
  by that reference, and returns only `{"error": "An internal error occurred.",
  "reference": …}` to the client. Support can look up the reference; the attacker
  learns nothing.
- **`client_response_unsafe`** — returns `str(exc)` to the client, included only
  to demonstrate the leak in the tests.

## Run it

Requires Docker.

```bash
bash tests/run_errors.sh
```

Expected tail:

```
 veil verbose errors: 10 passed, 0 failed
```

## Layout

```
veil.py            client_response (generic + logged detail) + client_response_unsafe (the demo)
tests/test_veil.py the two-way proof (raw handler leaks DSN/password, then generic hides it; detail logged under the ref)
tests/run_errors.sh runs it in a pinned Python image
.github/workflows/ CI: the verbose-error proof + shellcheck
```

## Limits (what this does and does not prove)

- **Turn off debug/verbose errors in production.** Frameworks ship a debug mode
  that renders tracebacks to the browser; the single most important step is
  disabling it in prod. `veil` models the handler you replace it with.
- **Status codes and timing leak too.** Distinguishing "no such user" from "wrong
  password", or differing response times, leaks information even with a generic
  body; return a uniform message for auth failures.
- **Don't log secrets even server-side in the clear.** The detail log is for
  operators, but still scrub credentials where you can and control access/retention
  (pairs with the companion `shroud` redaction repo).
- **`client_response_unsafe` is a teaching device** that must never ship.

## License

MIT — see [LICENSE](LICENSE).
