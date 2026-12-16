# Web2 and Client Security Reference

## Contents
1. Identity and authorization
2. Input handling and injection
3. Web and browser security
4. API and protocol security
5. Business logic and workflow
6. Mobile, desktop, extension, and agent clients
7. Cloud, infrastructure, CI/CD, and supply chain
8. Privacy and information exposure
9. Cross-cutting and edge-case families
10. Data leakage and API review checklist

Use the categories that fit the target. A category name is not a finding; prove attacker control, boundary crossing, and impact.

## 1. Identity and authorization
- Authentication bypass, account takeover, weak MFA/2FA, recovery/reset flaws, insecure account linking, username/email enumeration.
- Session fixation, cookie/token scope, bearer-token leakage, replay, expiry/revocation errors, JWT algorithm/claim/audience confusion, OAuth/OIDC redirect or state/nonce errors.
- IDOR / BOLA: cross-user access to records, objects, files, transactions, or APIs by changing identifiers.
- BFLA / function authorization: invoking admin or privileged functions as a lower-privileged user.
- Broken role/tenant/organization boundaries, privilege escalation, ownership transfer, invitation and membership errors.
- Missing step-up or server-side authorization; client-only gating; impersonation and confused-deputy paths.
- Race conditions in account linking, password change, MFA recovery, invitation acceptance, or access revocation.

## 2. Input handling and injection
- SQL, NoSQL, ORM, LDAP, XPath, and other query injection.
- OS/command injection; shell argument injection; code, template, expression, and interpreter injection.
- XSS: reflected, stored, DOM-based, mutation-based; unsafe HTML/Markdown/rendering and template contexts.
- SSRF, blind SSRF, URL parser confusion, DNS rebinding, redirect chains, and cloud metadata exposure.
- XXE, unsafe XML processing, entity expansion, and parser differentials.
- Path traversal, archive extraction traversal, local/remote file inclusion, unsafe file upload/download, MIME confusion.
- Insecure deserialization, unsafe object binding, prototype pollution, mass assignment, unsafe YAML/pickle/eval.
- CRLF/header injection, response splitting, log forging, host-header injection, open redirects.
- ReDoS/resource exhaustion only when explicitly permitted and demonstrated with low-impact test cases; never perform destructive load tests.

## 3. Web and browser security
- CSRF and cross-origin state changes; CORS origin/credential mistakes.
- Clickjacking/UI redress, CSP bypass with concrete impact, DOM clobbering, postMessage origin/source validation.
- Cache poisoning/deception, web cache key confusion, cross-user cache leaks.
- HTTP request smuggling/desynchronization, parser disagreement, method/content-type confusion.
- HSTS/TLS/certificate issues only with a concrete exploitable impact; avoid generic configuration-only claims.
- WebSocket authorization, origin validation, message replay, and cross-tenant channel access.
- Service worker, browser storage, local origin, URL handler, deep-link, and extension permission flaws.

## 4. API and protocol security
- BOLA/BFLA, excessive data exposure, hidden-field leakage, mass assignment, schema/GraphQL introspection with impact.
- Missing object ownership checks across REST, GraphQL, RPC, WebSocket, batch, export, and background-job endpoints.
- Pagination/filter/sort/tenant-scope bypass; inconsistent authorization between list/detail/export routes.
- Rate-limit, quota, and resource controls; only test at low volume and within rules.
- Replay, idempotency-key flaws, duplicate submission, transaction ordering, webhook signature/timestamp validation, callback trust.
- Desync/content-type parsing, request method override, parameter pollution, duplicate JSON keys, canonicalization and normalization differences.
- Error handling that leaks secrets/internal data or creates a security bypass. Do not treat a generic 2xx or error envelope as proof of successful processing.

## 5. Business logic and workflow
- Price, quantity, currency, recipient, asset, chain, discount, tax, fee, and rounding mismatches.
- Unauthorized order/transfer, wallet or account selection, approval/confirmation bypass, limit/threshold/allowance misapplication.
- Coupon/referral/reward abuse; refunds, chargebacks, credits, payout, subscription, billing, and accounting manipulation.
- Inventory/reservation/quota abuse, duplicate or partial execution, race conditions, stale state, TOCTOU, replay and missing idempotency.
- Invalid transitions: cancel/complete/reopen/approve/revoke/settle/withdraw/claim; rollback and compensation failures.
- Multi-step workflows and cross-service inconsistencies; state machine and invariant violations.
- Distinguish intended user control from unauthorized advantage. Demonstrate the violated invariant and safe impact, not merely an unexpected UI result.

## 6. Mobile, desktop, extension, and agent clients
- Insecure local storage, keychain/keystore use, backup leakage, logs, crash dumps, clipboard and notification exposure.
- Deep links, custom URL schemes, Android intents/exported components, iOS universal links, WebViews, IPC, file/provider permissions.
- Client-side trust, local config, update channels, unsigned artifacts, dependency provenance, insecure browser or extension messaging.
- Agent/plugin/skill prompt injection, untrusted retrieved content, tool misuse, command/browser execution, cross-user retrieval, unsafe approval flows, credential exposure.
- Supply-chain path: trace installer/source/version provenance, redirect/fallback registries, signature/hash checks, update decisions, install hooks, runtime identity, sandboxing, and accessible secrets. Treat a streamed shell installer or version-only gate as a review lead, not a confirmed exploit by itself.
- Config-to-credential routing: trace local endpoint/base-URL settings, precedence, redirects/proxies, and every auth-header/body sink. Check whether credentials are restricted to trusted origins; validate only with synthetic tokens and a controlled local mock, never by sending real credentials to an untrusted host.
- Consent and CLI flags: compare UI prompts, `--yes`/no-confirm options, client-side checks, server authorization, and final state change. A skipped local prompt or HTTP 2xx alone does not prove a protected action executed.
- Shell/OS launch sinks: trace URLs or fields from API responses into shell commands, process arguments, URL handlers, or browser launchers. Prefer structured argument APIs and safe-scheme allowlists; validate only with harmless local sentinels in an isolated environment.
- Analyze source -> transformation -> sink -> privilege. Separate same-user local compromise from remote exploitation; identify the real attacker precondition.

## 7. Cloud, infrastructure, CI/CD, and supply chain
- IAM/role trust, tenant isolation, exposed storage, secret/config exposure, metadata access, SSRF-to-cloud boundary, overbroad service accounts.
- CI/CD permission abuse, untrusted pull request workflows, artifact/release signing, provenance, dependency confusion/typosquatting, unsafe fallback registries.
- Package/plugin/skill publisher verification, mutable tags, missing hash/signature, version-only update checks, compromised maintainers, unsafe install hooks.
- Container/orchestration boundaries, secrets, service-to-service authorization, network segmentation, logging/retention gaps.
- Avoid broad scans, persistence, destructive changes, and testing third-party infrastructure without permission.

## 8. Privacy and information exposure
- Cross-user/tenant records, private conversations, support/debug endpoints, exports/backups, logs, analytics, metadata, secrets and personal data.
- Minimize access and retention. Stop exploration once exposure is established; capture only redacted, necessary proof.
- Check confidentiality, integrity, availability, privilege, financial impact, and scope separately.

## 9. Cross-cutting and edge-case families
- **Identity protocol edges:** review OAuth/OIDC redirect binding, state/nonce/PKCE, issuer/audience/tenant, token refresh/revocation, device-code and account-linking flows; test only with approved accounts and harmless callback endpoints.
- **API-specific surfaces:** GraphQL resolver-level authorization, batching/aliases/depth-cost controls, persisted queries and mutation semantics; gRPC method authorization, reflection exposure, metadata and serialization; ensure each route enforces the same identity/object/property rules.
- **DNS and edge infrastructure:** dangling DNS/subdomain ownership, host routing, CDN/origin trust, cache-key variance, stale assets, proxy normalization, TLS termination, and split-brain configuration. Check only in-scope domains and do not claim takeover without proving control safely.
- **Parser and encoding differentials:** compare proxy, framework, application, and downstream parsing of duplicate headers/keys, path normalization, Unicode, content types, HTTP versions, compression, multipart and archive formats; use harmless test inputs and stop if service stability changes.
- **Modernized classic bugs:** revisit XSS in SPA/DOM/Markdown/renderers, SQLi in ORM/filter/report builders, SSRF through URL-fetch/import/webhook features, traversal via archive/cloud object keys, and CSRF in API-backed state changes. Test the actual context and boundary rather than relying on old payload recipes.
- **SaaS and multi-tenant edges:** tenant switching, organization invitations, delegated/admin support actions, shared exports, background jobs, and service identities; model the confused-deputy and cross-tenant boundaries without accessing another tenant's data.
- **Availability and cost abuse:** queue/backlog, expensive search/export, fan-out, retry storms, third-party paid calls, and resource quotas. Review code/config or use low-impact authorized tests; never run load or cost-amplification tests without explicit approval.

## 10. Data leakage and API review checklist
- **Inventory:** within scope, map documented and observed hosts, API versions, routes, methods, content types, GraphQL operations, WebSockets, webhooks, exports, and debug/admin interfaces. Compare docs, SDK/client calls, and deployed behavior; do not brute-force undisclosed assets.
- **Response minimization:** with accounts and records you control, compare fields returned to what the caller is authorized to see. Check hidden/internal properties, role flags, tokens, identifiers, precise location, personal data, and object-property authorization; UI hiding is not data minimization.
- **Cross-account boundaries:** test only with program-approved accounts and synthetic records that you own. Check list/detail/search/export/batch and nested resources for tenant/owner scoping; never enumerate or read real users' records.
- **Error and diagnostic leakage:** inspect safe error paths for stack traces, SQL/query details, file paths, internal hosts, environment values, debug dumps, dependency versions, and secrets. Redact evidence and stop once sufficient proof is captured.
- **Client-side exposure:** review public JavaScript bundles, source maps, configuration, local storage, logs, crash reports, and mobile/desktop packages for accidentally embedded credentials or private endpoints. Do not use discovered secrets; report them through the program's secure channel.
- **Cache and transport leakage:** assess CDN/browser cache keys, `Cache-Control`, `Vary`, CORS, redirects, referrers, compression, and shared-cache behavior using only controlled accounts and harmless markers. Avoid requesting or retaining another user's cached content.
- **Files and backups:** review upload/download authorization, object-store ACLs, export links, signed-URL scope/expiry, backup/debug artifacts, metadata, archive paths, and deletion/retention. Use dummy files and minimal access; do not bulk-download.
- **Third-party and event paths:** check whether sensitive values reach analytics, logs, error trackers, webhook payloads, referrer headers, queues, or integrated APIs; evaluate signature, redaction, retention, and receiver authorization without probing out-of-scope providers.
- **API risk pass:** cover BOLA, broken authentication, object-property authorization, function authorization, resource limits, sensitive business flows, SSRF, misconfiguration, inventory/version drift, and unsafe consumption of third-party APIs. Prioritize authorization and data minimization before automated scanning.
- **Proof standard:** show the exact in-scope endpoint, controlled account/record, authorized-vs-actual field or access difference, and redacted response. A public endpoint or field existing is not a leak unless confidentiality or authorization is violated.
