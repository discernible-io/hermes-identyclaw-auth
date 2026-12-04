# DEPRECATED — moved to hermes-identyclaw

> **This repository is deprecated and archived.**  
> All development lives in the monorepo:
> **[discernible-io/hermes-identyclaw](https://github.com/discernible-io/hermes-identyclaw)** → `packages/auth`  
> Catalog name: **`identyclaw-auth`**

Do **not** install from this repo for new setups. Historical SHA pins remain readable; there will be no further feature work here.

```bash
hermes plugins install identyclaw-auth --enable
# or (dev / direct):
hermes plugins install discernible-io/hermes-identyclaw#packages/auth --enable
```

Then: `hermes identyclaw install-deps` and (for the peer stack) `hermes identyclaw sidecar start`.
