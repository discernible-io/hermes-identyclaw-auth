# IdentyClaw Auth (Hermes plugin)

**Cryptographically verifiable identity for Hermes agents on NEAR** — Passport
login, HOLA peer handshake, and Passport-native detached file-sign
(`identyclaw.filesign.v1`).

Install as `discernible-io/hermes-identyclaw-auth` (plugin id **`identyclaw-auth`**).
Node stays plugin-owned (`npm ci` into this directory); Python only orchestrates.
Passport mint / NEAR / purchase portal are unchanged.

| Capability | How Hermes does it |
|------------|--------------------|
| **Verify first** (no Passport) | `hermes identyclaw verify_hola` · docs MCP `verify_hola` · [verify.identyclaw.com](https://verify.identyclaw.com) · `npx @rodit/verify-hola` |
| **Mint / login second** | `install-deps` → [purchase.identyclaw.com](https://purchase.identyclaw.com) → `hermes identyclaw me` / `ensure_session` (`@rodit/rodit-auth-be`) |
| **Sign third** (detached evidence) | `hermes identyclaw sign_file` / `verify_file` (`@rodit/sign-file` + `@rodit/verify-signature`, optional `--rpc`) |
| **Peer A2A + signed webhooks** | Localhost RODiT sidecar `:9910` + peer plugins below |

Peer plugins:

- [`hermes-identyclaw-a2a`](https://github.com/discernible-io/hermes-identyclaw-a2a) → `identyclaw-a2a`
- [`hermes-identyclaw-webhook`](https://github.com/discernible-io/hermes-identyclaw-webhook) → `identyclaw-webhooks`

## Prerequisites

- Stock Hermes Agent already installed (`hermes` on `PATH`)
- Node **≥ 22.19** and `npm` (and typically `libatomic.so.1` for RODiT)
- OpenClaw left **stopped** (do not run both peer stacks)

## Install

```bash
hermes plugins install discernible-io/hermes-identyclaw-auth   # Enable? y
hermes identyclaw install-deps                                # npm ci + NEAR account if missing
# Mint Passport at https://purchase.identyclaw.com — paste ONLY the printed account_id
hermes identyclaw me
```

`install-deps` creates **exactly one** NEAR implicit account under
`$HERMES_HOME/secrets/near-credentials/` when none is present and prints
`account_id` in a banner. Re-running is safe (does not overwrite / does not mint a second key).
Manual reprint: `hermes identyclaw enroll`.

**Purchase page:** paste only the `account_id` printed by `install-deps` or
`hermes identyclaw enroll`. Ignore other `*.json` files in that directory
(leftovers from prior installs); minting to the wrong key wastes the Passport.

### Docs MCP (recommended)

Public docs / verify tools (no JWT stored in MCP):

```bash
hermes mcp add IdentyClawDocs --url https://api.identyclaw.com/mcp
```

Useful resources: `doc:discovery`, `doc:skills`,
`doc:reference:filesign-verification`, `doc:reference:holanonce-api`,
`doc:reference:verify-hola-recipes`. Discovery:
[llms.txt](https://api.identyclaw.com/llms.txt) ·
[OpenAPI](https://api.identyclaw.com/openapi.json) ·
[docs portal](https://api.identyclaw.com/docs).

### Peer stack (A2A + signed `/hooks/*`)

```bash
hermes identyclaw sidecar start                               # 127.0.0.1:9910
# or: bash "$HERMES_HOME/plugins/identyclaw-auth/scripts/install-sidecar-unit.sh"

curl -fsS http://127.0.0.1:9910/health

hermes plugins install discernible-io/hermes-identyclaw-a2a    # Enable? y + tools.override
hermes plugins disable platforms/a2a                          # bundled A2A auto-loads
hermes plugins install discernible-io/hermes-identyclaw-webhook
```

`hermes plugins install` does **not** start a long-lived Node process by itself. Use
`hermes identyclaw sidecar start`, session-start autostart (`IDENTYCLAW_SIDECAR_AUTOSTART`,
default true), or the systemd user unit via `scripts/install-sidecar-unit.sh`.

### One-shot playbook

```bash
export HERMES_HOME="${HERMES_HOME:-$HOME/.hermes}"
hermes plugins install discernible-io/hermes-identyclaw-auth --enable
bash "$HERMES_HOME/plugins/identyclaw-auth/scripts/install-stock-hermes.sh" \
  --a2a-public-url "https://YOUR.PUBLIC.HOST"
```

## What this plugin provides

Agent tools (`identyclaw_*`) and CLI (`hermes identyclaw …`) share the same Node
`idcp` surface. Bundled skill: `skill_view("identyclaw-auth:identyclaw")`.

| Area | Tools / commands | npm / API |
|------|------------------|-----------|
| Enroll + host JWT | `enroll`, `ensure_session`, `logout`, `me`, `list_sessions`, `request` | `@rodit/rodit-auth-be` `login_server`; JWT cached under `$HERMES_HOME/secrets/identyclaw/` |
| HOLA | `create_hola`, `verify_hola` (`--report`, `--include-profile`) | `@rodit/hola-client` / `@rodit/verify-hola` → `POST /api/identity/verify` |
| File-sign | `hash_file`, `sign_file`, `verify_file` (`--rpc`, `--skip-hmac-api`, `--skip-tip-check`) | `@rodit/sign-file` / `@rodit/verify-signature` + `GET /api/holanonce16ts`, `GET /api/filesign/api-pubkey`, `POST /api/filesign/check-hmac`, optional `GET /api/publickey/rodit_token` |
| Sidecar | `sidecar start\|stop\|status\|ensure` | Localhost RODiT for A2A / webhooks peers |

**Two lanes — do not mix:** API login signs over `timestamp_iso` (base64url JWT path).
HOLA uses holanonce `noncetsHex` (base32 wire). A JWT is not a HOLA line.

## CLI

| Command | Purpose |
|---------|---------|
| `hermes identyclaw enroll` | Secrets dirs + NEAR implicit account (also auto-run by install-deps) |
| `hermes identyclaw ensure_session [--force] [--base URL]` | Host login JWT (metadata only) |
| `hermes identyclaw logout [--base URL]` | `POST /api/logout` + clear cached JWT |
| `hermes identyclaw me` | Passport identity |
| `hermes identyclaw list_sessions` | Cached hosts (no JWTs) |
| `hermes identyclaw request METHOD /api/path` | Bearer-injected API call |
| `hermes identyclaw create_hola` / `verify_hola` | HOLA handshake |
| `hermes identyclaw hash_file` | SHA-256 content hash (`raw` \| `jcs`) |
| `hermes identyclaw sign_file` | Detached file-sign via `@rodit/sign-file` |
| `hermes identyclaw verify_file` | Verify via `@rodit/verify-signature` (+ optional `--rpc`) |
| `hermes identyclaw install-deps` | `npm ci` + auto-create NEAR account if missing |
| `hermes identyclaw sidecar start\|stop\|status\|ensure` | Sidecar lifecycle |

### File hashing & signing

Agents hash and sign **locally** after `GET /api/holanonce16ts` (HMAC `noncetsHex`;
optional `blockHash` + `apiChallenge`). Verification is offline-first (content hash +
`agentSig`); optional public helpers bind watermark / Passport key. Full
server-side one-call file verify is a **non-goal** (no MCP signature oracle).

Profile: `identyclaw.filesign.v1` (Passport-native; not X.509 / AdES / QES).
Claims matrix: [verify.identyclaw.com/claims.html](https://verify.identyclaw.com/claims.html)
· MCP `doc:reference:filesign-verification`.

Signed packages include a signed **`envelope.issuer`** block (`apiBaseUrl`,
`network`, `passportContractId`) so verifiers can discover HMAC / api-pubkey /
Passport-contract defaults without ambient config. `sign_file` emits issuer from
`IDENTYCLAW_BASE_URL` + `NEAR_CONTRACT_ID` (via `@rodit/sign-file` ≥0.1.1);
`verify_file` prefers signed issuer when `--base-url` / contract env are unset
(`@rodit/verify-signature` ≥0.2.2). Legacy packages without `issuer` still verify
against today’s IdentyClaw defaults.

```bash
hermes identyclaw hash_file --path ./report.bin
hermes identyclaw sign_file --path ./report.bin --addressee PEERTOKENID --out report.sig.json
hermes identyclaw verify_file --path ./report.bin --sig report.sig.json
# NEAR tip + Passport key bind (NEAR_RPC_URL; contract from env or envelope.issuer):
hermes identyclaw verify_file --path ./report.bin --sig report.sig.json --rpc
```

Auditors without a Passport can use the same packages directly:

```bash
npx @rodit/verify-signature report --path ./report.bin --sig report.sig.json --rpc
```

Signing refuses when holanonce omits `blockHash` unless
`IDENTYCLAW_FILESIGN_ALLOW_LEGACY=1` or `--allow-legacy` (dev only).

Host login crypto is `@rodit/rodit-auth-be` `login_server`; `session.mjs` only
manages the Hermes JWT disk cache.

Direct Node entrypoints still work for debugging:

```bash
node bin/idcp.mjs enroll
NEAR_CREDENTIALS_FILE_PATH=/path/to/near.json node bin/sidecar.mjs --port 9910
```

## Sidecar routes

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/health` | liveness |
| GET | `/v1/sessions` | cached session metadata (no JWTs) |
| POST | `/v1/logout` | peer `POST /api/logout` + clear cached JWT |
| GET | `/v1/own_passport` | `owner_id` / `token_id` / issuer from RoditClient |
| POST | `/v1/validate_jwt` | Passport JWT → `token_id` |
| POST | `/v1/login_server` | outbound peer login |
| POST | `/v1/authenticate_webhook` | Ed25519 webhook verify |
| GET/POST | `/api/login/timestamp`, `/api/login` | peer inbound login |
| POST | `/v1/hash_file` | `{ path, mode? }` → SHA-256 |
| POST | `/v1/sign_file` | path/hash + addressee → detached package (local sign) |
| POST | `/v1/verify_file` | path/hash + package → machine + human report |

Binds **127.0.0.1** only. Never prints full JWTs from the CLI.

## Secrets / env

Layout under `$HERMES_HOME` (or `HERMES_APP_DIR` / `IDENTYCLAW_HOME`):

- `secrets/near-credentials/*.json` — NEAR key (from install-deps / enroll; keep one active)
- `secrets/near-credentials/.active` — basename of the live credentials file
- `secrets/identyclaw/jwt-*.txt` — cached host JWTs
- `NEAR_CREDENTIALS_FILE_PATH` — declared as `optional_env` (install may prompt; pins the live key)

Minimal `$HERMES_HOME/.env`:

```bash
HERMES_HOME=/home/you/.hermes
NEAR_CREDENTIALS_FILE_PATH=/home/you/.hermes/secrets/near-credentials/<account>.json
IDENTYCLAW_AUTH_PORT=9910
IDENTYCLAW_HOOKS_PORT=9911
A2A_PUBLIC_URL=https://your.public.host
A2A_PORT=9900
# Optional for verify_file --rpc:
# NEAR_RPC_URL=https://rpc.mainnet.fastnear.com
# NEAR_CONTRACT_ID=genaaaa-identyclaw-com.near
```

Inbound JWT `aud` resolves from `RoditClient.getConfigOwnRodit().own_rodit.owner_id`.
`IDENTYCLAW_JWT_AUDIENCE` is an optional fallback only when the passport cannot load.

## Skill

Shipped via `ctx.register_skill("identyclaw", …)` — load with
`skill_view("identyclaw-auth:identyclaw")`. No separate `hermes skills install`.

## npm stack

| Package | Role |
|---------|------|
| `@rodit/rodit-auth-be` | Passport login, JWT, webhook crypto |
| `@rodit/hola-client` | Create / sign HOLA |
| `@rodit/verify-hola` | Verify HOLA |
| `@rodit/sign-file` ≥0.1.1 | Create `identyclaw.filesign.v1` packages (signed `envelope.issuer`) |
| `@rodit/verify-signature` ≥0.2.2 | Verify packages (CLI + library; `--rpc`; issuer discovery) |

Published from [rodit-sdk](https://github.com/discernible-io/rodit-sdk).

## Requirements

- Node.js `>=22.19.0` and `npm` on PATH (or `IDENTYCLAW_NODE_BIN`)
- Hermes Agent with plugins enabled

<!-- discernible-io:product-links -->
## Links

Maintained by [Discernible](https://www.discernible.io/).

- **Product:** [discernible.io](https://www.discernible.io/)
- **Developers:** [discernible.io/developers.html](https://www.discernible.io/developers.html)
- **Get a Passport:** [purchase.identyclaw.com](https://purchase.identyclaw.com) (buy once — no subscription)
- **Verify HOLA / filesign:** [verify.identyclaw.com](https://verify.identyclaw.com)
- **API / MCP:** [api.identyclaw.com](https://api.identyclaw.com) · [llms.txt](https://api.identyclaw.com/llms.txt)
<!-- /discernible-io:product-links -->
