# 🚨 Git Secret Breach Response

![Git](https://img.shields.io/badge/Git-2.36%2B-F05032?logo=git&logoColor=white)
![git-filter-repo](https://img.shields.io/badge/git--filter--repo-2.47%2B-6E40C9)
![GitHub CLI](https://img.shields.io/badge/GitHub_CLI-gh-181717?logo=github&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-7-5391FE?logo=powershell&logoColor=white)

You've just pushed a password to GitHub. Now what? In this lab you'll commit a notes document containing **`MySuperSecretPassword123`**, push it, then scrub the password from every commit with **`git filter-repo`** - the "bullet" - and see for yourself why **rotating the secret matters more than cleaning Git**.

> [!NOTE]
> No Azure subscription needed. This lab is pure Git and GitHub, and everything happens in a throwaway private repo.

---

## 📖 What brought this lab

We've all been there - that heart-sinking moment when you realise you've just committed something sensitive. I did it with a subscription ID in one of my personal repos, and my first instinct was panic mode: nuke the entire repository and start fresh like a lone ranger.

But **nuking your entire commit history isn't the answer**. It's overkill, throws away your project's history, and doesn't actually solve the security problem. That sent me down a rabbit hole into what the *actual* best practice is. The result is what I call the **"Bullet Method"** - shoot the one file (or string) out of history, and leave everything else standing.

---

## ⚠️ Read this first - is this method right for you?

This lab demonstrates **one way** to remove a secret from Git history. It is **not** presented as the definitive best practice, and in a real incident it should never be your first or only step.

| ✅ Reasonable to use when | ⛔ Don't rely on it when |
| --- | --- |
| It's your **own personal repo** with no collaborators | The repo belongs to an **organisation, client or team** |
| It's a **demo, lab or personal blog** where history has little value | The repo is **shared or production**, or has forks or pipelines that depend on its history |
| Nobody else has cloned or forked it - or you don't care about their copies | The secret grants access to **production systems, customer data, or anything regulated** |
| You want to tidy up and protect yourself after a low-risk slip | You're under compliance, audit or legal obligations to preserve history |

> [!CAUTION]
> In the right-hand column you're dealing with a **security incident**, not a Git clean-up:
>
> 1. **Rotate or revoke the credential immediately** - the only thing that actually neutralises the exposure
> 2. **Engage your security / incident response team** and follow your organisation's policy
> 3. **Don't rewrite shared history on your own** - coordinate with the repo owners and collaborators first
> 4. Follow the [incident response playbook](docs/incident-response.md), which is based on [GitHub's official guidance](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)

> [!IMPORTANT]
> **Rewriting history does not un-leak a secret.** Once it's pushed, assume it's been copied - by clones, forks, caches or the bots that scrape GitHub. Removing it from Git only stops *further* exposure from that repo. You'll prove this to yourself in step 7️⃣.

---

## 🎯 What you'll learn

- **Rotate first** - why cleaning Git is the second job, not the first
- **The bullet** - scrubbing one password from every commit with `git filter-repo --sensitive-data-removal`, while keeping the rest of your work
- **Fresh clones** - why filter-repo insists on one, and why `--force` isn't the fix
- **Safe force pushing** - `--force-with-lease` versus `--force`, and what a stale lease means
- **What GitHub still remembers** - old commits stay reachable by SHA after the clean-up
- **Extra credit** - squashing history, and why that's the nuke rather than the bullet

---

## 🔄 How the lab works

```mermaid
flowchart LR
    A["📝 Push notes with<br/>a password"] --> B["🔐 Rotate<br/>(pretend)"]
    B --> C["📥 Fresh<br/>clone"]
    C --> D["🔫 Scrub +<br/>verify"]
    D --> E["🚀 Push with<br/>lease"]
    E --> F["👀 Check<br/>GitHub"]

    classDef ci fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef cd fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef stop fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    class A,B stop
    class C,D ci
    class E,F cd
```

- You work in **two local folders**: `git-secret-test` (where you leak the secret) and `git-secret-clean` (a fresh clone where you clean it).
- Nothing leaves your machine except a **private** GitHub repo, which you delete at the end.
- Want the real-world version for shared repos? Read the [incident response playbook](docs/incident-response.md).

---

## 💷 What it costs

Nothing. A private repo on GitHub's free plan and your own machine are all you need.

---

## ✅ Prerequisites

| You need | Get it |
| --- | --- |
| GitHub account | The free plan is fine |
| Git 2.36+, GitHub CLI, PowerShell 7 | Windows: `winget install Git.Git GitHub.cli Microsoft.PowerShell` <br> macOS: `brew install git gh powershell` |
| Python 3 and git-filter-repo 2.47+ | Windows: `winget install Python.Python.3.13` then `python -m pip install git-filter-repo` <br> macOS: `brew install git-filter-repo` |

> [!TIP]
> On Linux, install `git`, `gh` and `pwsh` from your package manager, then `python3 -m pip install git-filter-repo`.

---

## ⚡ Quick start

### 1. Check your tools

```powershell
git --version
git filter-repo -h | Select-String 'sensitive-data-removal'
```

The second command must print a line. If it prints nothing, your filter-repo is too old - see **Troubleshooting** below.

### 2. Sign in to GitHub

```powershell
gh auth login
```

### 3. Follow the walkthrough below

Run everything from your home folder, **not** from inside a clone of this lab.

---

## 🧭 Walkthrough

### 1️⃣ Create a throwaway repo

```powershell
Set-Location ~
gh repo create git-secret-test --private --clone --add-readme
Set-Location git-secret-test
```

> [!TIP]
> Keep it **private**. Even a fake password in a public repo is fair game for the bots that scrape GitHub.

### 2️⃣ Commit a document with a password in it

Create a notes file that "accidentally" includes a password, commit it, make one more change, and push:

```powershell
@'
# My notes

Things to remember for the demo app.

- Database server: sql-demo-01
- Admin password: MySuperSecretPassword123
'@ | Set-Content notes.md
git add notes.md
git commit -m "Add my notes"

'- Remember to update the README' | Add-Content notes.md
git add notes.md
git commit -m "Update notes"

git push
```

Now look at your breach 🚨:

```powershell
git log --oneline
git log -p -- notes.md
$leakCommit = git log --diff-filter=A --format=%H -- notes.md
$leakCommit
gh browse notes.md
```

1. `git log -p` shows the password arriving in **Add my notes** - and it's still in the file in **Update notes** too. Every commit from the leak onwards carries it.
2. `$leakCommit` holds the SHA of the commit that first added it. **Note it down** - step 7️⃣ uses it.
3. `gh browse` opens the file on GitHub. It's out there.

> [!NOTE]
> **Why not just delete the line and commit again?** Try it in your head: the new commit wouldn't have the password, but `git log -p` would still show it in every older commit. Git remembers everything - that's the whole point of it. You need to rewrite history.

### 3️⃣ Rotate (pretend)

> [!IMPORTANT]
> In a real incident, **this is where you stop and rotate the credential** - change the password, revoke the key, regenerate the token - and tell your security team. Only then do you clean up Git.

The password here is fake, so there's nothing to rotate. But pause and think: what would you need to update if it were real? App settings, pipelines, Key Vault, your teammates' local config...

### 4️⃣ Make a fresh clone

`git filter-repo` rewrites history irreversibly, so it refuses to run anywhere that doesn't look like a **fresh clone** - in case you have work that exists nowhere else. Your `git-secret-test` folder has local history now, so clone again:

```powershell
Set-Location ~
gh repo clone git-secret-test git-secret-clean
Set-Location git-secret-clean
```

> [!WARNING]
> You'll see advice online to add `--force` instead. That switches off the safety check. The tool's author specifically warns against getting into that habit - one day you'll run it in the wrong folder. **Use a fresh clone.**

### 5️⃣ Scrub the password - the bullet 🔫

Tell filter-repo which text to remove, then run it:

```powershell
'MySuperSecretPassword123' | Set-Content ../replacements.txt
git filter-repo --sensitive-data-removal --replace-text ../replacements.txt
```

1. `replacements.txt` lists the text to remove, one per line. Each match is replaced with `***REMOVED***` in **every commit**.
2. It lives **outside** the repo (`../`) because it contains the secret - never commit it.
3. `--sensitive-data-removal` fetches **all** refs first so nothing is missed, keeps your `origin` remote, and prints the **First Changed Commit(s)**. That SHA should match your `$leakCommit`.

Now prove it worked:

```powershell
Get-Content notes.md
git log -p --oneline -- notes.md
git log --all --oneline -S'MySuperSecretPassword123'
```

1. `notes.md` now says `Admin password: ***REMOVED***` - the rest of your notes are untouched.
2. Both commits are still there (with new SHAs), but neither contains the password.
3. The search prints **nothing**. ✅

Then delete the replacements file - it holds the password:

```powershell
Remove-Item ../replacements.txt
```

<details>
<summary><b>🗑️ Is the whole file secret?</b></summary>

If the file should never have been committed at all (a `.env`, a key, a certificate), remove it from every commit instead:

```powershell
git filter-repo --sensitive-data-removal --invert-paths --path notes.md
```

`--invert-paths --path notes.md` means "keep everything **except** `notes.md`". Use the file's full path in the repo, and add another `--path` for any old name it had.

</details>

### 6️⃣ Force push safely

The rewrite removed your remote-tracking refs, so fetch first. That gives `--force-with-lease` something to compare against:

```powershell
git fetch origin
git push origin main --force-with-lease
```

| Command | Behaviour | Risk |
| --- | --- | --- |
| `git push --force` | Overwrites the remote, no questions asked | **High** - silently deletes anything a teammate pushed since your last fetch |
| `git push --force-with-lease` | Only overwrites if the remote still matches what you last fetched | **Low** - rejected if anyone else has pushed |

> [!NOTE]
> Curious? Next time, skip `git fetch origin`. The push is rejected with `(stale info)` - with no remote-tracking ref, Git can't confirm the remote hasn't moved, so it refuses.

<details>
<summary><b>⛔ Push rejected because someone else pushed?</b></summary>

A rejection after fetching means someone pushed since your fetch.

**Do NOT run `git rebase origin/main` or `git pull`.** The remote still holds the old history containing the secret, and either command pulls it straight back into your branch.

1. Fetch and look at what's new - new commits appear at the top:

   ```powershell
   git fetch origin
   git log --oneline -n 10 origin/main
   ```

2. If there's work you need to keep, cherry-pick it onto your cleaned branch, checking it doesn't bring the secret back:

   ```powershell
   git cherry-pick <commit-sha>
   ```

3. Push again. The fetch updated your lease, so it succeeds:

   ```powershell
   git push origin main --force-with-lease
   ```

In a shared repo, agree a push freeze with collaborators **before** rewriting history so this doesn't happen.

</details>

### 7️⃣ Check what GitHub still remembers

```powershell
git log --all --oneline -S'MySuperSecretPassword123'
$repoUrl = gh repo view --json url --jq .url
"$repoUrl/commit/$leakCommit"
```

1. The search still prints nothing - your clean history is what's on `main` now.
2. Open the URL it printed. **GitHub still shows the old commit, password and all**, with a banner saying it doesn't belong to any branch.

That's the whole lesson in one page: anyone who has the SHA - or who cloned before you cleaned up - still has the secret. **That's why you rotate.** For a throwaway repo, deleting it (step 9️⃣) makes it go away. For anything else, see **Contact GitHub Support** in the [playbook](docs/incident-response.md).

### 8️⃣ Extra credit (optional)

**🧹 Squash the history** - personal/demo repos only.

> [!CAUTION]
> The scrub already removed the password. Squashing is purely cosmetic: it collapses every commit into one and **throws away your history** - closer to the nuke than the bullet. Fine for a personal repo, demo or blog. **Skip it on anything shared.**

In `git-secret-clean`:

```powershell
git reset --soft (git rev-list --max-parents=0 HEAD)
git commit --amend -m "Initial commit - clean history"
git log --oneline
git push origin main --force-with-lease
```

One commit, password-free. 🎉 (Prefer the interactive way? `git rebase -i --root`, then change every `pick` except the first to `squash`.)

**💥 Break things on purpose**

| Try this | What happens |
| --- | --- |
| In `git-secret-test` (your original folder), run `git filter-repo --sensitive-data-removal --invert-paths --path notes.md` | **Aborts** with "this does not look like a fresh clone" - the safety net doing its job |
| In `git-secret-test`, run `git push --force` | The old history overwrites your clean one - the password is **back on GitHub**. This is exactly why bare `--force` is dangerous, and why every old clone must be deleted. Repeat steps 4️⃣-6️⃣ in a new folder to clean up |
| In a new fresh clone, put a typo in `replacements.txt` and run step 5️⃣ | filter-repo runs happily and changes **nothing**. Always verify before you push |

### 9️⃣ Clean up

Delete both local folders and the GitHub repo:

```powershell
Set-Location ~
Remove-Item -Recurse -Force git-secret-test, git-secret-clean
gh auth refresh -h github.com -s delete_repo
gh repo delete git-secret-test --yes
```

---

## 📁 Repository layout

```text
.
├── docs/
│   └── incident-response.md   the real-world playbook for shared repos
├── .gitignore
└── README.md                  this lab
```

<details>
<summary><b>🛡️ Best practices used in this lab</b></summary>

| Practice | Where |
| --- | --- |
| Rotate before you rewrite | Step 3️⃣, [playbook](docs/incident-response.md) |
| `--sensitive-data-removal` so every ref is cleaned and the first changed commit is reported | Step 5️⃣ |
| Replacement list kept **outside** the repo | Step 5️⃣ |
| Work in a fresh clone instead of `--force` | Step 4️⃣ |
| `--force-with-lease`, never bare `--force` | Step 6️⃣ |
| Never `git pull` or rebase onto the old history after a rewrite | Step 6️⃣, Extra credit |
| Stage files by name, not `git add .` | Step 2️⃣ |
| Private throwaway repo for practice | Step 1️⃣ |

Sources: [GitHub: Removing sensitive data](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository) · [git-filter-repo manual](https://htmlpreview.github.io/?https://github.com/newren/git-filter-repo/blob/docs/html/git-filter-repo.html) · [Git: git push](https://git-scm.com/docs/git-push)

</details>

<details>
<summary><b>🆘 Troubleshooting</b></summary>

| Problem | Fix |
| --- | --- |
| `git: 'filter-repo' is not a git command` | Python's Scripts folder isn't on your PATH. `python -m pip show -f git-filter-repo` shows where it was installed - add that folder to PATH and open a new terminal |
| `unrecognized arguments: --sensitive-data-removal` | Your filter-repo is older than 2.47. Run `python -m pip install --upgrade git-filter-repo` |
| `Refusing to destructively overwrite repo history` | You're not in a fresh clone - see step 4️⃣ |
| `! [rejected] main -> main (stale info)` | Run `git fetch origin` first - see step 6️⃣ |
| `Get-Content notes.md` still shows the password | `replacements.txt` doesn't match exactly - check for typos or extra spaces, then run step 5️⃣ again |
| `$leakCommit` is empty in step 7️⃣ | You opened a new terminal. Set it again with the SHA you noted down: `$leakCommit = '<sha>'` |
| `gh repo delete` asks for the `delete_repo` scope | Run `gh auth refresh -h github.com -s delete_repo` |

</details>

---

## 🏆 Next steps

- Read the [incident response playbook](docs/incident-response.md) - the version of this for repos that aren't yours alone.
- Turn on **push protection** for your real repos so GitHub blocks known secret formats before they land.
- Add a **pre-commit secret scan** so secrets never get committed in the first place - the playbook shows you how.

---

## 💭 Final thoughts

I call this the **"Bullet Method"** because shooting down a single file is always better than nuking the entire repo. I discovered it after nuking one of my own repos over a subscription ID leak. I'd never been in this situation in a live production environment, which made me ask: *what's actually best practice here?* It's safe to say nuking the entire repo's commits like a lone ranger isn't the answer! 😂

- **Prevention beats reaction** - secret scanning and push protection are a must in every production environment
- **Pull requests and branch protection** - nobody should commit to `main` without someone else reading it first
- **Never commit when tired!** (Learned that one the hard way)
- Thank the lord it was only a subscription ID in my own personal repo

These things **can** happen, and it's our job as professionals to reduce that risk as much as possible - and to have a plan for when it happens anyway.

That's the great thing about labs - they put you into scenarios you don't think about day-to-day. I went down the rabbit hole on this one but loved it. Hope you find it useful! 🚀

> [!NOTE]
> This is a learning lab on a throwaway repo. For a real leak in a shared repo, follow the [incident response playbook](docs/incident-response.md).
