# Bug Bounty Prompts

> Use together with [`00-template.md`](00-template.md). Always paste the program's **scope and rules** into the context block first; out-of-scope testing can get you banned or create legal exposure.
> Shared topics live in one place: GraphQL/REST/content discovery in [`content-discovery-and-api.md`](content-discovery-and-api.md); SSRF, IDOR, uploads and chaining in [`pentest-methodology.md`](pentest-methodology.md).

## Index
1. [Finding impactful bugs on mature programs](#1-finding-impactful-bugs-on-mature-programs)
2. [Scope and asset mapping](#2-scope-and-asset-mapping)
3. [Mobile app testing](#3-mobile-app-testing)
4. [OAuth / OIDC flow testing](#4-oauth--oidc-flow-testing)
5. [Business logic flaws](#5-business-logic-flaws)
6. [Automated low-hanging-fruit monitoring](#6-automated-low-hanging-fruit-monitoring)
7. [Triage and prioritization](#7-triage-and-prioritization)
8. [Report writing](#8-report-writing)

---

## 1. Finding impactful bugs on mature programs

> I am testing `{program}` (scope pasted above). Suggest research strategies for programs with mature security that go beyond scanner output:
> - uncommon configuration and protocol-handling differences between components (proxy vs. origin, CDN vs. app),
> - undocumented features found via JavaScript analysis, public changelogs, API docs and public issue trackers,
> - mismatches between frontend assumptions and backend validation,
> - state-machine problems: invalid transitions, forced browsing beyond the designed flow.
>
> For each strategy give: what to look for, how to confirm safely, and what makes the finding high-impact (not just present).

## 2. Scope and asset mapping

> Explain how to build an accurate asset inventory for `{program}` **strictly within the published scope**: certificate transparency, passive DNS, ASN and IP ranges owned by the organization, subdomain permutation based on naming conventions seen in the in-scope assets (e.g. `staging-`, `beta-`), and public disclosed reports for this program. Include how to check each discovered asset against the scope rules **before** testing it, and how to handle assets shared with third parties (do not test them).

## 3. Mobile app testing

> Design a testing approach for the `{Android/iOS}` app of `{program}`:
> - static analysis: decompile, review manifest/entitlements, hardcoded secrets, exported components,
> - dynamic analysis: Frida/Objection instrumentation, traffic interception with a proxy (certificate pinning handling in my own test device),
> - backend checks reached through the app: authentication, excessive data exposure, CORS, token handling,
> - local storage and client-side logic that trusts the user.
>
> Output a checklist aligned with OWASP MASVS/MASTG (state the version; VERIFY if unsure).

## 4. OAuth / OIDC flow testing

> Give a precise methodology to test the OAuth 2.0 / OpenID Connect flows of `{app}`:
> - `redirect_uri` validation (exact match vs. prefix/wildcard),
> - `state` and `nonce` handling, PKCE enforcement,
> - token leakage via Referer, fragments, logs or browser history,
> - scope handling and consent screens, token audience/binding, cross-account linking,
> - flow downgrade (code to implicit) where the provider still allows it.
>
> For each check: request to observe, expected secure behavior, and what a vulnerable response looks like. Reference RFC 6749, RFC 7636 and the OAuth Security BCP (RFC 9700) where relevant.

## 5. Business logic flaws

> Create a framework to find business logic flaws in `{app description}`:
> - map user stories and roles, then write abuse cases per workflow (pricing, coupons, refunds, invites, limits),
> - test workflow ordering, replay, and concurrency (race conditions, with a safe request count),
> - rate-limit design flaws, and trust relationships between services or identity providers.
>
> Output a worksheet: workflow | assumption | abuse case | test | evidence | business impact.

## 6. Automated low-hanging-fruit monitoring

> Design a **rate-limited, scope-aware** pipeline that monitors for newly appearing in-scope assets and common exposures:
> - dependency vulnerabilities in public client bundles (`retire.js`, `osv-scanner`),
> - exposed `.git`, `.env`, backups and debug endpoints via known-path checks (`nuclei` templates),
> - change detection on subdomains, IPs and JS files,
> - secret scanning of the organization's *own public* repositories.
>
> Include scope allow-lists, request throttling, deduplication and how to verify findings manually before reporting. Findings must be confirmed manually; scanners alone are not reports.

## 7. Triage and prioritization

> Given these leads: `{list}`, rank them by expected impact, likelihood of being valid, likelihood of being a duplicate, and time to validate. Explain what to test next for the top three and when to abandon a lead.

## 8. Report writing

> Write a bug bounty report from these notes: `{notes}`. Use: title, summary, affected asset, severity with CVSS vector and justification, step-by-step reproduction, proof of concept (minimal, no third-party data), impact in business terms, remediation, and references. Keep it reproducible by a triager in under 10 minutes.
