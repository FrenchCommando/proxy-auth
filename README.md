# Self-hosted Authelia auth layer (Raspberry Pi)

A single self-hosted authentication layer fronting multiple personal apps on a
Raspberry Pi (arm64). One Authelia instance protects every app via a reverse
proxy: log in once, and every app under the same parent domain is covered (SSO).

This repo is a **reproduction manual, not a backup.** The running Pi is
disposable, derived state — the output of applying this repo. If the SD card
dies, you rebuild from here, from zero. Nothing is ever pushed back from the Pi.
Secrets are **regenerated on the Pi, never stored here** (the repo holds the
*method*, never the values).

## Request path

```
browser → edge nginx (native on Pi, terminates TLS)   ← host-side, by hand, out of scope
        → docker nginx (auth_request + Remote-* headers)
        → app container
```

All auth happens one hop in, at the docker nginx. The native edge nginx is a
dumb TLS-terminating forwarder and is **not** managed by this repo.

## Layout

```
auth/         STACK 1 — docker nginx + Authelia; owns the `proxy` network
sample-app/   STACK 2 — template app that joins `proxy` as external
SETUP.md      the from-bare-Pi runbook — start here to deploy
CLAUDE.md     the spec: hard invariants and the rationale behind every decision
```

## Where to go next

- **Deploying it?** Follow [SETUP.md](SETUP.md) top to bottom — prerequisites,
  on-Pi secret generation, bring-up, edge TLS, verification, and the
  add-an-app checklist.
- **Changing it?** Read [CLAUDE.md](CLAUDE.md) first. The hard invariants there
  (loopback-only ports, real `Host` preserved, auth on every app path, etc.) are
  load-bearing — several have non-obvious failure modes if broken.
