<div align="center">

# 🛰️ AMIC — GitHub Organization Guidelines

**Research & Technology · How we name, build, and ship**

![Scope](https://img.shields.io/badge/scope-org--wide-6366f1?style=flat-square)
![Applies to](https://img.shields.io/badge/applies_to-all_members-8b5cf6?style=flat-square)
![Review](https://img.shields.io/badge/reviewed-quarterly-06b6d4?style=flat-square)

</div>

---

## 🏷️ Repository naming

Everything is **project-first**. The codename leads, the role follows.

```
<codename>-<role>[-<qualifier>]
```

| Role | Meaning | Example |
|:--|:--|:--|
| `core` | The primary implementation | `airis-core` |
| `svc` | A deployable service | `helios-svc-ingest` |
| `app` | User-facing application | `ivy-app-console` |
| `lib` | Shared library or SDK | `airis-lib-python` |
| `infra` | Terraform, k8s, deploy config | `helios-infra-prod` |
| `research` | Notebooks, experiments, papers | `ivy-research-eval` |
| `data` | Datasets, pipelines, schemas | `airis-data-corpus` |
| `docs` | Documentation-only | `helios-docs` |

**Codename rules**

- One word, pronounceable, lowercase in repo names — `airis`, `ivy`, `helios`
- Registered in `amic-index` before the first repo is created, so two teams don't independently claim *Atlas*
- Never renamed once public. Retire the codename and start a new one instead.
- Cross-project repos drop the codename and take the `amic-` prefix: `amic-index`, `amic-eslint-config`

> [!WARNING]
> A codename is not a security control. Don't rely on *Helios* being opaque to outsiders — if the work is sensitive, the repo is private and access is scoped. Obscurity protects nothing.

---

## 🔒 Visibility

Default is **private**. Research repos stay private until the work is published or cleared.

Before flipping anything public:

- [ ] Secret scan across full history — `gitleaks detect --log-opts="--all"`
- [ ] No unpublished results, unfiled IP, or partner data anywhere in the history
- [ ] `LICENSE` present and correct
- [ ] Owner sign-off recorded on the issue

> [!IMPORTANT]
> Notebooks are the usual leak. They carry outputs, embedded data, and sometimes keys in cell metadata. Strip outputs before committing — wire up `nbstripout` as a pre-commit hook and stop thinking about it.

---

## 🌿 Branching

- `main` is always deployable and always protected
- Branch names carry the project: `airis/feat-batched-decode`, `helios/fix-ingest-retry`
- Research spikes live on `<codename>/spike-<topic>` and are expected to be thrown away — that's the point of a spike, not a failure of one
- Auto-delete branches on merge

---

## 📝 Commits

Conventional commits, scoped to the project:

```
feat(airis): add batched decoding path
fix(helios): retry ingest on 429
exp(ivy): sweep learning rate 1e-5 to 1e-3
chore(deps): bump torch to 2.4.0
```

Standard types plus one of ours: **`exp`** for experiment runs and sweeps. It keeps research churn out of the changelog while leaving it in the history where you can find it later.

---

## 🔀 Pull requests

| Requirement | Standard | Sensitive* |
|:--|:--:|:--:|
| Approvals | 1 | 2 |
| CI green before review | ✅ | ✅ |
| Linked issue | ✅ | ✅ |
| Security review | — | ✅ |

<sub>*auth, payments, infra, anything handling partner or personal data</sub>

One logical change per PR. The description explains **why** — the diff already covers what. Squash merge by default.

---

## 🛡️ Branch protection on `main`

Enable everywhere:

- Require a PR before merging
- Require approvals, dismiss stale ones on new commits
- Require status checks to pass
- Require conversation resolution
- Block force pushes and deletions

---

## 🔑 Secrets

- Never commit credentials, keys, tokens, or `.env`. Gitignore them in the first commit.
- Runtime secrets live in the secrets manager. CI secrets live in GitHub Secrets.
- Enable secret scanning **and** push protection org-wide
- Model weights, checkpoints, and large datasets go to object storage or LFS — never straight into git

> [!CAUTION]
> If something leaks: **rotate first, clean history second.** Rotation is the fix. Rewriting history is cleanup, and it does nothing about the credential someone already cloned.

---

## 👥 Access and teams

- Access flows through **teams**, never to individuals
- Teams mirror projects plus function: `@AMIC-Research-and-Technology-Projects/airis`, `@AMIC-Research-and-Technology-Projects/helios`, `@AMIC-Research-and-Technology-Projects/infra`, `@AMIC-Research-and-Technology-Projects/security`
- Default permission `write`; `admin` for repo owners only
- Owner role stays with a small named group
- 2FA required for everyone, no exceptions
- Review access quarterly and whenever someone changes teams or leaves

---

## 🧭 Ownership

Every repo names an owner in its README and ships a `CODEOWNERS`:

```
*                @AMIC-Research-and-Technology-Projects/airis
/infra/          @AMIC-Research-and-Technology-Projects/infra
/notebooks/      @AMIC-Research-and-Technology-Projects/airis-research
```

---

## 🐛 Issues

Bugs go on the repo they affect. Use the templates in `.github/ISSUE_TEMPLATE/`.

`bug` · `feature` · `experiment` · `docs` · `security` · `blocked` · `good first issue`

Stale issues close after 60 days of silence. Closing isn't rejection — reopen it if it still matters.

---

## 📦 Archiving

Dead repos get **archived**, never deleted. Add a line at the top of the README saying what replaced it and when. Deleting destroys history and breaks every link pointing at it — including the ones in old papers and slide decks.

---

## ⚙️ Org-wide defaults

Anything in the `.github` repo applies to every repo that doesn't override it. Set it once here instead of copying into thirty projects.

---

<div align="center">
<sub>Questions or exceptions → <b>@AMIC-Research-and-Technology-Projects/infra</b> · Last reviewed YYYY-MM</sub>
</div>
