# .github

Organization-wide defaults for **AMIC Research and Technology**.

Files here apply to every repository in the org that does not define its own version. Change something once here rather than in thirty projects.

## What's in this repo

| Path | Purpose |
|:--|:--|
| `profile/README.md` | The public landing page at [github.com/AMIC-Research-and-Technology-Projects](https://github.com/AMIC-Research-and-Technology-Projects) |
| `ORG_GUIDELINES.md` | Internal conventions — naming, branching, secrets, access |
| `CONTRIBUTING.md` | Default contributing guide, inherited org-wide |
| `CODE_OF_CONDUCT.md` | Default code of conduct, inherited org-wide |
| `SECURITY.md` | Vulnerability reporting and disclosure policy |
| `CODEOWNERS` | Default review routing |
| `PULL_REQUEST_TEMPLATE.md` | Pre-filled PR body |
| `ISSUE_TEMPLATE/` | Bug, feature, and experiment forms |
| `.github/workflows/` | Reusable CI workflows |

> [!NOTE]
> `profile/README.md` only renders on the org page from that exact path. A README at the root of this repo — this file — is not the profile.

## Overriding

A repo that needs different rules adds its own file at its root. GitHub prefers the repo's copy and ignores the org default for that repo only.

## Changing these

Open a PR. Anything affecting security policy or access rules needs owner approval.
