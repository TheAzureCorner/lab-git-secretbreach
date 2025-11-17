# 🧪 Hands-On Example: Removing Secrets from Git History

This guide walks you through a practical example of removing a leaked password from Git history.

## 📋 Setup

### 1. Create a Test Repository

```bash
# Create a new directory
mkdir git-secret-test
cd git-secret-test

# Initialize Git
git init
```

### 2. Create Files with "Leaked" Secret

```bash
# Create a config file with a password
echo "DATABASE_PASSWORD=Ishouldnotbehere123!" > config.env

# Create a README
echo "# My Test App" > README.md

# Commit both files
git add .
git commit -m "Initial commit with config"
```

### 3. Make More Commits

```bash
# Add more content
echo "console.log('Hello World');" > app.js
git add app.js
git commit -m "Add app.js"

echo "node_modules/" > .gitignore
git add .gitignore
git commit -m "Add gitignore"

echo "## Installation" >> README.md
git add README.md
git commit -m "Update README"
```

### 4. Verify the Secret Exists

```bash
# Check commit history
git log --oneline

# Verify the secret is in history
git log --all --full-history -p -- config.env
```

You should see `DATABASE_PASSWORD=Ishouldnotbehere123!` in the output. This is our "breach"! 🚨

---

## 🔫 Step 1: PURGE (The "Bullet")

Now we'll remove the sensitive file from all commits using `git filter-repo`.

### Install git-filter-repo

```bash
pip install git-filter-repo
```

### Remove the Sensitive File

```bash
# Remove config.env from entire history
git filter-repo --path config.env --invert-paths
```

### Verify It's Gone

```bash
# Try to find it - should return nothing
git log --all --full-history -- config.env

# Check current files
ls
```

The `config.env` file should be completely gone from history! ✅

---

## 🧹 Step 2: SQUASH (Optional Cleanup)

Now let's optionally squash the cleaned history into a single, clean commit. This step tidies up your commit history after removing sensitive data.

### Interactive Rebase

```bash
# Squash all commits
git rebase -i --root
```

An editor will open showing all your commits:

```text
pick a1b2c3d Initial commit with config
pick e4f5g6h Add app.js
pick i7j8k9l Add gitignore
pick m0n1o2p Update README
```

### Change to Squash

Change all but the first `pick` to `squash` (or just `s`):

```text
pick a1b2c3d Initial commit with config
squash e4f5g6h Add app.js
squash i7j8k9l Add gitignore
squash m0n1o2p Update README
```

Save and close the editor.

### Edit the Commit Message

Another editor will open with all commit messages. Replace with:

```text
Initial commit - Clean history
```

Save and close.

### Verify the Squash

```bash
# Should show only 1 commit now
git log --oneline

# Check the files are still there (except config.env)
ls
```

You should now have a single, clean commit with no trace of the password! 🎉

#### Why This Two-Step Approach?

**Surgical precision over scorched earth.** The purge + squash method lets you:

- Remove sensitive data completely from Git history
- Clean up messy commit history into coherent commits
- Preserve your project's work without starting from scratch

---

## 🚀 Step 3: Force Push Safely

### Use `--force-with-lease` Instead of `--force`

If you had pushed this to a remote repository, use `--force-with-lease` for safer force pushing.

**The Key Difference:**

| Command | Behavior | Risk |
|---------|----------|------|
| `git push --force` | Overwrites remote unconditionally | **HIGH** - Can delete teammate's work |
| `git push --force-with-lease` | Only pushes if remote hasn't changed | **LOW** - Rejects if others have pushed |

### Why `--force` is Dangerous

**Disaster Scenario:**

1. **9:00 AM** - You pull latest changes
2. **9:05 AM** - Teammate pushes critical bug fix
3. **9:10 AM** - You run `git push --force`

**Result:** Teammate's bug fix is permanently deleted.

### How `--force-with-lease` Protects You

`--force-with-lease` maintains a "lease" (memory) of the remote branch state. It only pushes if that state hasn't changed.

**Safe Scenario:**

1. **9:00 AM** - You pull (lease established)
2. **9:05 AM** - Teammate pushes new work
3. **9:10 AM** - You run `git push --force-with-lease`

**Result:** Push **REJECTED** - you're warned about new changes.

### Push the Cleaned History

```bash
# Safe force push
git push origin main --force-with-lease
```

---

### 🚦 When Push is Rejected (Stale Lease)

A rejection means someone pushed since your last fetch. Here's how to proceed:

#### 1. Fetch Latest Changes

```bash
git fetch origin
```

#### 2. Rebase Your Work

```bash
git rebase origin/main
```

This replays your cleaned commits on top of new work, integrating both histories.

#### 3. Push Again

```bash
git push --force-with-lease
```

✅ Push succeeds with both your security fix and teammate's changes integrated.

**💡 Pro Tip:** This workflow prevents accidentally overwriting others' work during emergency responses.

---

## ✅ Final Verification

### Confirm Password is Completely Gone

```bash
# Search for the password in all history
git log --all --full-history -S"Ishouldnotbehere123!" -p

# Should return nothing!
```

### Check Repository Status

```bash
# View final commit
git log --oneline

# List files
ls

# Check repository size (should be smaller)
git count-objects -vH
```

---

## 🎓 Key Takeaways

✅ **PURGE** removed the sensitive file from all commits  
✅ **SQUASH** condensed the cleaned history into one commit  
✅ The password `Ishouldnotbehere123!` is completely gone  
✅ Your repository is now clean and secure  

---

## 🔄 Start Over

Want to try again? Reset your test repository:

```bash
cd ..
rm -rf git-secret-test
```

Then start from the Setup section again!

---

**Remember:** In a real breach scenario, you must **ROTATE THE CREDENTIALS FIRST** before cleaning Git history! 🔐

---
