# AGENTS.md

Repo-specific notes for agents working in the Fullsend sandbox on this
monorepo. General coding guidance lives in the agent definition; this file
covers only the things about *this* repo and *this* sandbox that have
previously led an agent astray.

## Yarn and the sandbox proxy

The code harness loads `.fullsend/env/yarn-proxy.env` inside the sandbox.
It sets `YARN_HTTP_PROXY` and `YARN_HTTPS_PROXY` from the sandbox proxy
environment. Repository-wide `.yarnrc.yml` needs no proxy settings.

If `yarn install` still can't reach the registry, do **not** conclude the
network is blocked just because `yarn` fails. `npm` is wired to the proxy
independently of `yarn`'s config (it honours `HTTP_PROXY`/`HTTPS_PROXY`
directly), so `npm view <pkg>` or `npm ping` is a more reliable reachability
check than `yarn`-side failures alone. And `curl`/`wget` are **not** on the
sandbox's binary allowlist — a failed `curl` proves nothing about network
reachability, only that `curl` isn't permitted to open sockets. Don't use it
to diagnose connectivity.

For a one-off proxy override, set `YARN_HTTP_PROXY="$HTTP_PROXY"` or
`YARN_HTTPS_PROXY="$HTTPS_PROXY"` in the command environment rather than
persisting a proxy URL.

## An empty `.yarn/cache` is normal

`.yarnrc.yml` does not set `enableGlobalCache: false`, so Yarn 4 populates
the **global** cache outside the repo. `.yarn/cache` staying empty during a
long `yarn install` is the expected state, not evidence of a blocked
download or a stalled install.

## Let `yarn install` finish

This is a large monorepo with a second workspace under `dynamic-plugins/`. A
cold `yarn install --immutable` can take several minutes. Let it run to
completion rather than killing it on early impatience.

If an install genuinely fails, fix the cause and re-run it. Do **not**
hand-edit `package.json` or `yarn.lock` entries from a version manifest as a
substitute for a real install: the result is unverifiable and desynchronizes
the lockfile. On run 34879198625 this consumed the remaining time budget
without producing a usable commit.
