# Content Discovery and API Testing Prompts

> Use together with [`00-template.md`](00-template.md). Content discovery generates a lot of traffic: always include your rate-limit and scope rules.

## Index
1. [Content discovery methodology](#1-content-discovery-methodology)
2. [API endpoint discovery](#2-api-endpoint-discovery)
3. [Discovery on hardened apps (CSP/HSTS context)](#3-discovery-on-hardened-apps-csphsts-context)
4. [Business logic in APIs](#4-business-logic-in-apis)
5. [REST API testing checklist](#5-rest-api-testing-checklist)
6. [GraphQL testing](#6-graphql-testing)
7. [ffuf and dirsearch guide](#7-ffuf-and-dirsearch-guide)
8. [From discovery to validated findings](#8-from-discovery-to-validated-findings)

---

## 1. Content discovery methodology

> Draft a structured content discovery approach for `{target}` that balances coverage with low noise:
> - passive sources first (Wayback Machine, Common Crawl, public code search, certificate transparency),
> - active discovery with `ffuf`, `dirsearch` or `feroxbuster` using wordlists matched to `{stack}`,
> - DNS discovery and permutations, and how to detect and filter **wildcard DNS** responses,
> - recursive expansion of versioned and environment paths (`/api/v1/`, `/v2/`, `/dev/`),
> - exposed repositories, backups and config files, and directory listing,
> - validation: fingerprinting and confirming each hit (status, size, content, soft-404 baseline).
>
> Include recommended request rates for `{rate limit}`.

## 2. API endpoint discovery

> Describe an end-to-end method to find undocumented API endpoints on `{target}`:
> - parsing JavaScript bundles and source maps for URLs (`LinkFinder`, `subjs`, or manual review),
> - capturing mobile or SPA traffic with a proxy,
> - checking OpenAPI/Swagger/GraphQL descriptors and common docs paths,
> - naming-convention fuzzing (`/internal/`, `/admin/`, `/v1/`), limited by scope and rate,
> - testing discovered endpoints for missing authentication, verbose errors and data exposure.
>
> Output an endpoint inventory table: method | path | auth required | roles | data returned | notes.

## 3. Discovery on hardened apps (CSP/HSTS context)

> HSTS and CSP are **browser-enforced** and do not block command-line tools such as `ffuf`; explain what actually affects discovery on a hardened app (WAF/CDN rules, rate limiting, bot protection, mTLS, geo restrictions) and how to adapt: lower rate, realistic headers, session handling, and `-k` only for certificate errors in a lab. Also cover browser-side signals: CSP violation reports in the console, stack traces and source maps revealing paths, and CDN fingerprinting. Only use DNS zone transfer checks on domains in scope.

## 4. Business logic in APIs

> Design a methodology to identify business logic issues in `{API description}`:
> - parameter and sequence manipulation,
> - state-dependent flows executed out of order (e.g. confirming an order without payment),
> - object relationships (`user_id`, `order_id`, tenant IDs) used across accounts,
> - mass actions (applying discounts or changes to unintended objects),
> - how to automate flow mutation with Burp macros/extensions or a small script using **two test accounts**.
>
> Include what business impact to demonstrate and how to prove it with minimal data.

## 5. REST API testing checklist

> Produce a checklist and toolset for testing the REST API of `{app}` against the OWASP API Security Top 10 (state the edition; VERIFY if unsure):
> - authentication: JWT validation, token lifetime and revocation, weak secrets (offline check against own test tokens),
> - authorization: BOLA (object level), BFLA (function level), property level (excessive exposure / mass assignment),
> - resource consumption and rate-limit design (including trusting client-supplied IP headers),
> - injection: SQL, NoSQL, XML/JSON parsers, command injection in parameters,
> - inventory: old API versions and shadow endpoints.
>
> Tools: Postman, Burp Suite, Autorize, `jwt_tool`, `nuclei`.

## 6. GraphQL testing

> Explain a systematic pentest approach for the GraphQL API at `{endpoint}`:
> - introspection status and schema recovery when disabled (field suggestion, clairvoyance-style techniques),
> - authorization on every query, mutation and nested field/relationship (BOLA, BFLA),
> - over-fetching and deep/nested query limits, aliases and batching for rate-limit and brute-force controls,
> - mass assignment through input objects,
> - injection through arguments and resolvers,
> - denial-of-service controls (query depth/cost limits) **assessed by configuration review, not by load**.
>
> Tools: `InQL`, `GraphQLmap`, Burp extensions. Give remediation per class.

## 7. ffuf and dirsearch guide

> Write a practical guide to `ffuf` and `dirsearch` for hidden resource discovery:
> - threading and rate control (`-rate`, `-t`, delay) and why it matters for `{rate limit}`,
> - choosing wordlists by tech stack,
> - filtering and matching (`-mc`, `-fc`, `-fs`, `-fw`, auto-calibration) to handle soft 404s and wildcard responses,
> - recursion depth and time budgeting,
> - saving structured output (JSON) for downstream processing.
>
> Verify every flag against the current tool help; mark VERIFY if unsure.

## 8. From discovery to validated findings

> I have a list of discovered endpoints from `ffuf`/`gau`/`httpx`. Propose a **scope-checked, rate-limited** pipeline to triage them: probe liveness, group by technology, run targeted `nuclei` templates relevant to `{stack}`, then queue the remaining items for manual testing of open redirect, XSS, IDOR, SSRF and logic issues. Include a scope allow-list step at the start, request throttling, and a rule that every finding is manually confirmed before it is reported.
