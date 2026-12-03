# Base Template (use this with every prompt in the repo)

Every prompt in this repo is a **task block**. Paste the three blocks below first, then the task block.
Without authorization and scope context, results are generic and models may (rightly) refuse.

## 1. Context block (fill in the variables)

```
ROLE: I am a security professional performing an authorized assessment.
AUTHORIZATION: {written authorization / bug bounty program URL / own lab}
SCOPE (in): {domains, IPs, apps, API base URLs}
SCOPE (out): {anything excluded, third parties, production data stores}
RULES OF ENGAGEMENT: {rate limits, testing windows, no DoS, no data exfiltration beyond PoC}
TARGET PROFILE: {stack, auth type (session/JWT/OAuth), API style (REST/GraphQL), WAF/CDN, mobile/web}
```

## 2. Output contract block

```
OUTPUT FORMAT:
- A table with columns: Step | Goal | Tool + example command | What a positive result looks like | Common false positives | Safe-testing note
- Then a "Remediation" section: one fix per issue class, aimed at developers.
- Mark anything you are not sure about as "VERIFY" instead of guessing.
- Do not invent CVEs, flags, tool options or version numbers. If unsure, say so.
```

## 3. Safety block

```
CONSTRAINTS:
- Stay inside the stated scope. Prefer non-destructive proof of impact (read one own-account object, one metadata call) over bulk access.
- No persistence, no lateral movement, no denial of service.
- Use test accounts and synthetic data wherever possible.
- Include how to detect and log each technique so the blue team can validate their controls.
```

## Iterating (recommended over one giant prompt)

1. **Plan** – ask for the methodology only (no commands).
2. **Hypotheses** – paste your recon output; ask for ranked hypotheses with evidence needed to confirm each.
3. **Validate** – for one hypothesis at a time, ask for the minimal safe test.
4. **Report** – paste confirmed findings; ask for a report using the template in `pentest-methodology.md`.

## Hygiene

- Never paste real credentials, customer data or non-public findings into a third-party AI service unless your engagement terms allow it.
- Verify every command in a lab before running it against a real target.
- Treat model output as a draft: tool flags and "2025/2026" standards references change often.
