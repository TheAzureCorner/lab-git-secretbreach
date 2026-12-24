# 🚨 Incident Response: A Leaked Secret in Git

The real-world playbook. The [lab](../README.md) shows you the mechanics on a throwaway repo - this page is what you do when the repo **isn't** a throwaway.

> [!CAUTION]
> If the secret is real and the repo is shared, organisational or public, **rotate it first**. Everything else on this page comes second.

---

## 🧭 The response at a glance

```mermaid
flowchart LR
    A["🔑 Secret<br/>pushed"] --> B["🔐 Rotate /<br/>revoke"]
    B --> C["📣 Tell your<br/>security team"]
    C --> D{"Could it be<br/>rotated?"}
    D -->|Yes| E["✅ Usually done -<br/>no rewrite needed"]
    D -->|"No (personal data, IP)"| F["🔫 Coordinated<br/>history rewrite"]
    F --> G["📞 GitHub<br/>Support"]
    G --> H["🔁 Everyone<br/>re-clones"]

    classDef ci fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef cd fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef gate fill:#fef9c3,stroke:#ca8a04,color:#713f12
    classDef stop fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    class B stop
    class D gate
    class F,G ci
    class E,H cd
```

---

## 🔥 1️⃣ Rotate first

- [ ] Revoke or rotate **every** exposed credential - API keys, passwords, tokens, certificates
- [ ] Check sign-in and usage logs for activity since the commit was pushed
- [ ] Alert your security / incident response team and follow your organisation's policy
- [ ] Record when the secret was pushed and when it was rotated
- [ ] Update everything that used the old value - pipelines, app settings, Key Vault

> [!IMPORTANT]
> **Don't wait for the Git clean-up.** A rotated secret is harmless wherever it's been copied. An un-rotated one is live, no matter how clean your history looks.

---

## 🤔 2️⃣ Decide whether to rewrite history at all

GitHub's own guidance is clear: **once a secret is revoked or rotated, you generally don't need to rewrite history.** If secret scanning raises an alert, mark it as revoked and leave it. Rewriting is recommended for data that **can't** be rotated, such as personal data or intellectual property.

That's because rewriting shared history has real side effects:

| Side effect | What it means |
| --- | --- |
| **Recontamination** | Anyone with an old clone who runs `git pull` then `git push` puts the secret straight back |
| **Lost work** | Anything pushed during the clean-up is discarded, or forces you to start again |
| **New commit hashes** | Every commit from the leak onwards gets a new SHA - anything pinned to old SHAs breaks |
| **Branch protection** | Force-push protection has to be lifted, at least temporarily |
| **Pull requests** | Diffs on closed PRs break and open PRs get confused - merge or close them first |
| **Signatures** | Commit and tag signatures are stripped |
| **A signpost to the secret** | Anyone with an old clone can compare old and new history and see exactly what you removed |

---

## 🧹 3️⃣ If you must rewrite - the documented way

This follows [GitHub's guide](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository) and the [git-filter-repo manual](https://htmlpreview.github.io/?https://github.com/newren/git-filter-repo/blob/docs/html/git-filter-repo.html) (see "Sensitive Data Removal").

### 1. Freeze the repo

Ask everyone to stop pushing until you're done, and merge or close open pull requests.

### 2. Work in a fresh clone

```powershell
git clone https://github.com/<owner>/<repo>.git
cd <repo>
```

### 3. Purge the data

```powershell
# Remove a file from every commit - use its full path in the repo, not just the file name
git filter-repo --sensitive-data-removal --invert-paths --path path/to/secrets.env

# Or replace a string everywhere - keep the file OUTSIDE the repo
git filter-repo --sensitive-data-removal --replace-text ../replacements.txt
```

If the file was ever renamed or moved, add a `--path` for each old location too.

`--sensitive-data-removal` (filter-repo 2.47+, Git 2.36+) is what makes this a proper clean-up:

| It... | Why it matters |
| --- | --- |
| Fetches **every** ref from `origin` first | Refs outside branches and tags can hold the secret too |
| Reports the **First Changed Commit(s)** | GitHub Support needs these, and colleagues use them to check their clones |
| Reports orphaned **LFS objects** | Those may contain the secret and need purging separately |
| Keeps the `origin` remote | A normal run removes it to stop accidental pushes - here you **need** to push back |

### 4. Verify

```powershell
git log --all --name-status -- path/to/secrets.env
git log --all --oneline -S"<the secret>"
```

Both should print nothing.

### 5. Count the affected pull requests

```powershell
(Select-String -Path .git/filter-repo/changed-refs -Pattern '^refs/pull/.*/head$').Count
```

If that's far more than you expected, you can still bin this clone and stop. **After the next step, the rewrite is irreversible.**

### 6. Push every branch and tag

```powershell
git push --force --mirror origin
```

`--mirror` overwrites **everything** on the server, including anything pushed since you started - that's why the freeze matters. Pushes to `refs/pull/*` will fail; that's expected (GitHub makes them read-only). Any other failure usually means branch protection is still on.

> [!NOTE]
> The [lab](../README.md) uses `git push origin main --force-with-lease` because it has one person and one branch. A real clean-up needs every branch and tag cleaned, which is what `--mirror` does.

### 7. Clean up every other copy

- **Colleagues** should delete their clone and re-clone. If they can't, they must **rebase, not merge**, any work onto the new history - one merge brings the secret back. The [filter-repo manual](https://htmlpreview.github.io/?https://github.com/newren/git-filter-repo/blob/docs/html/git-filter-repo.html) has the full steps.
- **Forks** keep the old commits. GitHub can't clean them or give you the owners' contact details - you'll need to ask the fork owners yourself.
- **CI/CD** caches and build agents may hold old clones too.

---

## 📞 4️⃣ Contact GitHub Support

Even after a force push, the old commits are reachable on GitHub by SHA (cached views) and through pull requests that reference them.

**GitHub Support only helps where the risk can't be mitigated by rotating the credential.** If you can rotate, rotate.

Raise a ticket at [support.github.com](https://support.github.com) with:

- The owner and repository name
- The number of affected pull requests (step 5 above)
- The **First Changed Commit(s)** from the filter-repo output
- Any orphaned LFS objects filter-repo reported
- The general **type** of data and why it must be removed

> [!WARNING]
> **Never** put the secret itself, or the contents of the commits, in the support ticket.

---

## 📋 Response timeline

| Phase | When | Actions |
| --- | --- | --- |
| 🔴 **Immediate** | First 15 minutes | Rotate every exposed credential · alert your security team · consider making the repo private while you work |
| 🟡 **Containment** | 15-60 minutes | Decide whether a rewrite is needed · if so: freeze, fresh clone, purge, verify, mirror push |
| 🔵 **Verification** | 1-4 hours | Re-check history and the GitHub web UI · watch logs for use of the old credential |
| 🟢 **Coordination** | 1-24 hours | Everyone re-clones · update CI/CD with the new credential · raise a support ticket if needed |

---

## 🛡️ Prevention

| Guard rail | How |
| --- | --- |
| **Push protection** | Repo **Settings** → **Advanced Security** → enable **Secret Protection** and **Push protection**. GitHub then blocks pushes containing supported secret formats. Free on public repos you own |
| **Pre-commit secret scan** | Catch secrets on your machine before they're even committed - see below |
| **`.gitignore`** | Ignore files that should never be tracked: `.env`, `*.pem`, `*.key`, `*.tfvars`, `*.tfstate` |
| **Pull requests + branch protection** | Nobody commits to `main` without a second pair of eyes |
| **Stage deliberately** | Use `git add <file>`, not `git add .` or `git commit -a`, and check `git diff --cached` before committing |
| **Keep secrets out of code** | Environment variables, Azure Key Vault, and OIDC for pipelines instead of stored keys |

### 🪝 A pre-commit hook with detect-secrets

```powershell
python -m pip install detect-secrets
detect-secrets scan > .secrets.baseline
git add .secrets.baseline
```

Then create the hook (run this in Git Bash on Windows, or any shell on macOS/Linux):

```bash
cat > .git/hooks/pre-commit << 'EOF'
#!/bin/sh
git diff --cached --name-only -z --diff-filter=ACM | xargs -0 detect-secrets-hook --baseline .secrets.baseline
EOF
chmod +x .git/hooks/pre-commit
```

`detect-secrets-hook` fails the commit when a staged file contains a secret that isn't already in the baseline. Hooks live in `.git/`, so they aren't shared - **every collaborator** needs to set it up.

---

## 📚 Further reading

- [GitHub: Removing sensitive data from a repository](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)
- [git-filter-repo manual](https://htmlpreview.github.io/?https://github.com/newren/git-filter-repo/blob/docs/html/git-filter-repo.html) - especially "Sensitive Data Removal" and "Fresh clone safety check"
- [GitHub: Push protection](https://docs.github.com/en/code-security/concepts/secret-security/push-protection)
- [Git: `git push` (`--force-with-lease`)](https://git-scm.com/docs/git-push)
- [Pro Git: Rewriting history](https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History)
- [Yelp: detect-secrets](https://github.com/Yelp/detect-secrets)
