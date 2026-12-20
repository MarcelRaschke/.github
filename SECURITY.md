# Security Policy

This repository holds the default community health files for [@MarcelRaschke](https://github.com/MarcelRaschke).
Unless a repository ships its own `SECURITY.md`, this policy applies to it.

Most repositories on this account are **forks of upstream projects**. Security issues in those belong to the upstream
maintainers, not here.

## Scope

**Covered — projects maintained here:**

| Project | Description |
| --- | --- |
| [djjessejay.ch](https://github.com/MarcelRaschke/djjessejay.ch) | Personal site and DJ archive, deployed via GitHub Pages |
| [jessejay.ch](https://github.com/MarcelRaschke/jessejay.ch) | Artist site, developed in a fork of `jessejay-ch/jessejay.ch` |
| [Blue-Dimension-](https://github.com/MarcelRaschke/Blue-Dimension-) | Radio show site |
| [djjessejay-demos](https://github.com/MarcelRaschke/djjessejay-demos) | Web demos and hardware pages |
| [cy8er.dev](https://github.com/MarcelRaschke/cy8er.dev) | Portfolio |

Also in scope: changes this account makes inside forks (`jessejay.ch`, `netbox`, `freqtrade`, `renovate`,
`Download-Artefakt`) and anything specific to how a deployment here is configured or hosted.

**Not covered — report upstream instead:**

Upstream code in forked repositories, including `three.js`, `jest`, `wpt`, `docs-v2`, `ipfs-docs` and the projects
above. Those are separate communities with their own security processes; a report filed here cannot reach them and
leaves the issue unpatched for every other user.

## Supported versions

Only the default branch of an actively maintained project receives fixes. There are no backports to release tags,
feature branches, or archived and experimental repositories. A fix ships as a commit on the default branch and, where
applicable, as a redeploy.

## Reporting a vulnerability

**Preferred: GitHub private vulnerability reporting.**

1. Open the affected repository's **Security** tab.
2. Choose **Report a vulnerability**.
3. Submit the report as a private security advisory.

Direct link, replacing `<repository>`:

```text
https://github.com/MarcelRaschke/<repository>/security/advisories/new
```

If private reporting is not enabled for the repository in question, open an issue that states only that you have a
security matter and asks for a private channel. **Do not include vulnerability details, proof-of-concept code, or
affected URLs in a public issue.**

Please write in English or German.

## What to include

- Repository, commit or deployed URL affected.
- Impact: what an attacker gains, and under which preconditions.
- Reproduction steps with a minimal proof of concept.
- Affected versions or the deployment where you observed it.
- Suggested fix or mitigation, if you have one.
- Whether and when you intend to disclose publicly.

## What to expect

This is a personally maintained project, handled on a best-effort basis:

- Acknowledgement of the report within **3 business days**.
- Initial assessment and severity triage within **10 business days**.
- A coordinated disclosure timeline of **90 days** by default, shortened or extended by mutual agreement.
- Credit in the published advisory, if you want it.

There is **no bug bounty program** and no monetary reward for reports.

## Out of scope

- Vulnerabilities in forked upstream code — report these upstream.
- Vulnerabilities in third-party dependencies without a demonstrated exploit path in a deployment here.
- Findings from automated scanners reported without a proof of concept.
- Theoretical weaknesses without a described impact.
- Denial-of-service, volumetric, or load testing against live infrastructure.
- Social engineering, phishing, or physical attacks against the maintainer.
- Self-XSS, clickjacking, or missing hardening headers on pages that perform no sensitive action.
- Spam and marketing reports.

## Safe harbor

Research conducted in good faith under this policy is welcome. We will not pursue legal action or report you to
platforms for accidental, good-faith violations of this policy. That protection depends on you:

- Testing only against your own accounts and instances, or where you have explicit permission.
- Not accessing, modifying, or exfiltrating data that is not yours.
- Not degrading service availability.
- Giving reasonable time to fix the issue before public disclosure.

## Disclosure

Fixed issues are published as a GitHub Security Advisory in the affected repository. Please do not disclose publicly
before an advisory is released or the agreed timeline has passed.
