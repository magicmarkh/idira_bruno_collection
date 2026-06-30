# Idira API Collection (Bruno)

A [Bruno](https://www.usebruno.com/) collection covering the **CyberArk "Idira" Identity Security Platform** API family, generated from the public docs at <https://api-docs.cyberark.com/>.

> **Status:** Working reference, not actively maintained. Update pieces as you need them. Request bodies, base URLs, and example values are starting points — verify against the live docs before relying on any single call.

---

## Purpose

One place to explore and exercise every documented Idira API against your own tenant. It mirrors the structure of the official API portal: one collection per product, broken down by API and by functional area (tag).

Coverage: **12 products / 41 APIs / ~393 requests.**

---

## Layout

```
Idira/
├── Platform Token.yml              # Get the shared ISPSS bearer token (run this first)
├── opencollection.yml              # Bruno collection root
├── environments/
│   └── ML.yml                      # Tenant variables (subdomain, tenant_id, tokens, ...)
├── Secrets Manager API Collection/ # Hand-built, curated (see notes below)
│   ├── Secrets Manager Token.yml
│   ├── Secrets Manager SaaS/
│   └── Secure Workload Access (SWA)/
└── <Product> API Collection/       # One per product (Identity, Secrets Hub, SIA, SCA, ...)
    └── <API name>/                 # One folder per API
        └── <Tag>/                  # One folder per OpenAPI tag
            └── <Operation>.yml     # One request per endpoint
```

Operations with no tag sit directly under their API folder.

### The collections

| Collection | APIs | Requests |
|---|---|---|
| Access API | 1 | 2 |
| Access Control Policies API | 1 | 6 |
| Access Requests API | 1 | 6 |
| Cloud Discovery Service API | 1 | 4 |
| Identity APIs | 24 | 232 |
| Risk Management API | 1 | 4 |
| Secrets Hub API | 1 | 25 |
| Secrets Manager API | 2 | 40 |
| Secure AI Agents API | 1 | 14 |
| Secure Cloud Access API | 1 | 23 |
| Secure Infrastructure Access API | 6 | 31 |
| Workspace Delegation API | 1 | 5 |

---

## Getting started

1. Open the collection in Bruno and select the **`ML`** environment.
2. Fill in the environment variables (see below) for your tenant.
3. Run **`Platform Token`** — it stores `access_token` for every bearer-auth collection.
   - For Secrets Manager, also run **`Secrets Manager Token`** (it depends on `access_token` and stores `secrets_mgr_saas_token`).
4. Open any request, fill in the `{param}` path segments, and send.

---

## Authentication

Two token flows:

| Used by | Header | Set by |
|---|---|---|
| Everything except Secrets Manager | `Authorization: Bearer {{access_token}}` | `Platform Token.yml` (`bru.setVar`) |
| Secrets Manager SaaS + SWA | `Authorization: Token token="{{secrets_mgr_saas_token}}"` | `Secrets Manager Token.yml` |

`Platform Token` does an OAuth2 client-credentials grant against `https://{{tenant_id}}.id.cyberark.cloud/oauth2/platformtoken` using `client_id` / `client_secret`. Tokens are short-lived — re-run when you start getting `401`s.

---

## Environment variables (`environments/ML.yml`)

| Variable | Meaning | Example |
|---|---|---|
| `tenant_id` | ISPSS / Identity tenant ID | `abv4527` |
| `subdomain` | Tenant subdomain for service hosts | `murphyslab` |
| `client_id` / `client_secret` | OAuth2 service-user credentials (secret) | — |
| `access_token` | Bearer token (set at runtime by Platform Token) | — |
| `secrets_mgr_saas_token` | Conjur token (set at runtime) | — |
| `group_identifier`, `issuer_name`, `trust_domain_name`, ... | Example path-param values used by the curated Secrets Manager requests | — |

---

## Nuances & caveats

- **Hosts are written inline and consistently** as `https://{{subdomain}}.<service>.cyberark.cloud/...`, except the Identity APIs which use `https://{{tenant_id}}.id.cyberark.cloud/...`. There are no intermediate base-URL variables — only the atomic `{{subdomain}}` and `{{tenant_id}}`. Hosts come from each spec's `servers` block; a few products only published a SwaggerHub mock server, so their real host was inferred (e.g. Secrets Hub → `{{subdomain}}.secretshub.cyberark.cloud`). **Confirm the host for a product before trusting it.**
- **Path parameters are literal `{param}` placeholders** in the URL (e.g. `/access/{csp}/eligibility/groups`). Replace them per call. The exception is the curated **Secrets Manager API Collection**, which uses fillable `{{variable}}` path params with example values in the environment.
- **Example request bodies are generated from each spec's schema** (using the spec's own examples/defaults where present). They are structurally valid shapes, not vetted payloads — some carry the vendor's placeholder quirks (e.g. `"string"`, odd example strings). Treat them as templates.
- **CyberArk Identity is RPC-style.** Most Identity endpoints are `POST` even for reads (e.g. `/Roles/AssignSuperRights`). That's faithful to the API, not a mistake.
- **Optional query params are omitted**; only required ones are pre-added. Add pagination/filter params as needed.
- **The Secrets Manager collection is curated by hand**; the other 11 were bulk-generated, so they are more uniform but less polished.

---

## Regenerating / extending

The bulk collections were produced by extracting the OpenAPI spec embedded in each api-docs.cyberark.com page (a React-Router/turbo-stream payload) and rendering request files from it. To add or refresh a product, pull its spec the same way and follow the folder convention above. (Generation scripts were run ad-hoc and are not committed.)
