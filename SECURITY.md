# Security Policy

## Reporting a vulnerability

**Do not open a public issue.**

Report it privately through either:

- **GitHub Security Advisories** — the "Report a vulnerability" button on the affected repository's Security tab. Preferred, since it keeps the discussion attached to the code.
- **Email** — [security@amic.my](mailto:security@amic.my)

Please include:

- What the issue is and roughly how bad you think it is
- Steps to reproduce, or a proof of concept
- Affected repository, version, or commit
- Any deployment conditions required to trigger it

## What happens next

| Stage | Target |
|:--|:--|
| Acknowledgement | 3 working days |
| Initial assessment | 10 working days |
| Fix or mitigation plan communicated | 30 days |
| Public disclosure | After a fix ships, coordinated with you |

We'll keep you updated as we go, including when something takes longer than the target above. If you don't hear back within the acknowledgement window, please email again — assume the message got lost rather than ignored.

## Disclosure

We ask for coordinated disclosure: give us a reasonable window to ship a fix before going public. We won't use that as a way to sit on the issue indefinitely, and we'll agree a date with you.

We're happy to credit you in the advisory. Tell us how you'd like to be named, or say if you'd rather stay anonymous.

## Scope

**In scope** — any public repository in this organization, and any service it deploys that we operate.

**Out of scope**

- Findings that require physical access to a user's device
- Social engineering of our staff
- Automated scanner output with no demonstrated impact
- Reports about third-party dependencies where the upstream project is the right recipient — though we'd still like to know if we're affected
- Missing security headers or configuration issues with no realistic exploit path

## Safe harbour

We won't pursue legal action against researchers who act in good faith: stay within scope, avoid privacy violations and service disruption, don't access or modify data that isn't yours, and give us reasonable time to respond before disclosing. If you're unsure whether something is in bounds, ask first.

We do not currently run a paid bug bounty.
