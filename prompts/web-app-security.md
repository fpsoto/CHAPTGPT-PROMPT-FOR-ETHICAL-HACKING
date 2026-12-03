# Web Application Security Prompts

> Use together with [`00-template.md`](00-template.md) (context, output contract, safety). Variables in `{braces}`.

## Index
1. [Vulnerability checklist](#1-vulnerability-checklist)
2. [OWASP Top 10 test plan](#2-owasp-top-10-test-plan)
3. [CSP and security headers review](#3-csp-and-security-headers-review)
4. [End-to-end black-box plan](#4-end-to-end-black-box-plan)
5. [WAF / IPS effectiveness testing](#5-waf--ips-effectiveness-testing)
6. [Authentication and authorization audit](#6-authentication-and-authorization-audit)
7. [Secrets and token management](#7-secrets-and-token-management)
8. [Assessment reasoning walkthrough](#8-assessment-reasoning-walkthrough)

---

## 1. Vulnerability checklist

> For a `{stack}` application, produce a checklist of vulnerability classes that are commonly missed: HTTP parameter pollution, request smuggling / desync, web cache poisoning and deception, and modern XSS (DOM, mutation, template injection). For each: how to detect it safely, tooling, a minimal benign proof-of-concept (e.g. a canary string or `alert`-free marker rather than a weaponized payload), expected indicators, and the developer fix.

## 2. OWASP Top 10 test plan

> Using the **current published OWASP Top 10 edition** (state which edition and year you are using; mark VERIFY if unsure), map each category to a test plan for `{app description}`. Include Burp Suite workflows, CLI checks, what evidence to capture, and mitigations for developers and blue teams. Highlight which categories are most relevant to `{stack}`.

## 3. CSP and security headers review

> Review how to assess the effectiveness of a Content Security Policy and related headers (HSTS, X-Content-Type-Options, Referrer-Policy, Permissions-Policy, COOP/COEP) on `{target}`. Cover: header misconfiguration detection, evaluating a policy with CSP Evaluator, common weak patterns (unsafe-inline, wildcard sources, JSONP endpoints, reusable nonces, missing `base-uri`/`object-src`), and how to confirm a weakness is exploitable in context. For each finding, give the hardened policy that fixes it.

## 4. End-to-end black-box plan

> Create a phased black-box test plan for `{target}` within the stated scope: recon, endpoint enumeration, session management analysis, authentication and authorization, logic flaws, privilege escalation vectors, and **impact demonstration limited to non-destructive proof** (no persistence). Output as a checklist with manual and automated tools per step, plus the evidence to collect for the report.

## 5. WAF / IPS effectiveness testing

> I am validating whether the WAF/IPS in front of `{target}` actually protects the application, with the owner's approval. Explain how to: fingerprint the WAF product and ruleset (e.g. `wafw00f`), run standardized test suites (e.g. `gotestwaf`) and interpret the block rate, test parsing differentials (encoding normalization, content-type handling, chunking, HTTP version handling), and verify that the **origin** is not reachable directly. For every gap, describe the detection signal and the virtual-patching or rule-tuning fix. Do not provide working bypass payloads for specific vendors' rules; describe test categories.

## 6. Authentication and authorization audit

> Design an audit framework for authentication and authorization in `{app}` using `{auth type}`. Cover: credential-stuffing and brute-force *controls* (lockout, rate limiting, detection), MFA enrollment and recovery flow weaknesses, session fixation and invalidation on logout/password change, JWT validation issues (alg handling, key confusion, weak secrets, claim validation), and IDOR / broken RBAC checks across at least two roles. Use my test accounts `{roles}` only. Provide a test matrix (role x endpoint x method) and expected vs. actual results.

## 7. Secrets and token management

> Part A: list best practices for storing and rotating API keys, tokens and credentials in Git, containers and serverless.
> Part B: give a **testing methodology** for detecting mismanagement in `{repo / app / cloud accounts in scope}`: source and history scanning (e.g. `gitleaks`, `trufflehog`), secrets in client bundles and source maps, environment-variable exposure, cloud metadata exposure (IMDSv2 enforcement on AWS, equivalent controls on GCP/Azure), and CI/CD logs. For each, include how to confirm a leaked secret is live **without using it beyond a read-only validity check**, and the rotation steps.

## 8. Assessment reasoning walkthrough

> Walk through, step by step, how an experienced consultant reasons during a web app assessment of `{target description}`: which questions they ask about parameter relationships, state transitions, hidden functionality and developer assumptions, and what evidence moves a hypothesis from "suspected" to "confirmed". End with a prioritized list of hypotheses and the cheapest safe test for each.
