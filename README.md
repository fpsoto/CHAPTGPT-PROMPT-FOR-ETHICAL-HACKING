# ChatGPT Prompts for Authorized Web Security Testing

Prompt collection for security professionals, bug bounty hunters and students working on **systems they are authorized to test** (signed engagement, a bug bounty program's scope, or their own lab).

> Fork of [IamNiskey/CHAPTGPT-PROMPT-FOR-ETHICAL-HACKING](https://github.com/IamNiskey/CHAPTGPT-PROMPT-FOR-ETHICAL-HACKING), reworked with a shared template, variables, output contracts and remediation focus.

## Structure

| File | Contents |
|---|---|
| [`prompts/00-template.md`](prompts/00-template.md) | **Start here.** Context, output and safety blocks to paste before any prompt, plus the iteration workflow |
| [`prompts/web-app-security.md`](prompts/web-app-security.md) | Vulnerability checklists, OWASP, CSP/headers, WAF testing, auth audit, secrets |
| [`prompts/bug-bounty.md`](prompts/bug-bounty.md) | Scope mapping, mobile, OAuth, business logic, monitoring, triage, reports |
| [`prompts/content-discovery-and-api.md`](prompts/content-discovery-and-api.md) | Content discovery, API discovery, REST, GraphQL, ffuf/dirsearch |
| [`prompts/pentest-methodology.md`](prompts/pentest-methodology.md) | SPA, black-box, hybrid, SSRF, IDOR, uploads, chaining, report template |
| [`prompts/supabase-audit.md`](prompts/supabase-audit.md) | (Español) Auditoría defensiva de proyectos Supabase: RLS, Auth, Storage, Edge Functions, Realtime, CI continuo |

## How to use

1. Fill in and paste the **context block** from `00-template.md` (authorization, scope, rules of engagement, target profile).
2. Paste the **output contract** and **safety** blocks.
3. Paste one task prompt, replacing `{variables}`.
4. Iterate: plan, hypotheses, validate one at a time, report.
5. **Verify** all commands, flags, standards editions and references before use. Models can be wrong or outdated.

## What changed from the original

- Added authorization/scope context and a non-destructive-proof policy to every workflow.
- Parameterized prompts (`{target}`, `{stack}`, `{auth type}`, ...) and added a structured output format with remediation.
- Corrected technical inaccuracies (e.g. HSTS/CSP do not affect CLI tools, "wildcard DNS" terminology) and removed risky advice (uploading payloads to VirusTotal, persistence).
- Reframed WAF "evasion" as WAF effectiveness testing; reframed persistence as bounded impact demonstration.
- Removed duplicated topics across files, added missing steps (triage, report writing), renamed files to `.md`.

## Responsible use

Only test what you own or have explicit written permission to test. Respect program scope, rate limits and data-handling rules. Do not paste client data or undisclosed vulnerabilities into third-party AI services unless your contract allows it. The authors take no responsibility for misuse.
