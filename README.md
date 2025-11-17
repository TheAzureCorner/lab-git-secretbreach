# 🚨 Git Secret Breach Response Guide

Emergency procedures for removing sensitive data from remote Git repositories.

## 📖 What Brought This Guide

We've all been there - that heart-sinking moment when you realise you've just committed sensitive credentials to a Git repository. I learned this lesson the hard way when I accidentally pushed a subscription ID to one of my personal repos. My first instinct? Panic mode - nuke the entire repository and start fresh like a lone ranger.

But here's the thing: **nuking your entire commit history isn't the answer**. It's overkill, destroys valuable project history, and doesn't actually solve the security problem. That incident sent me down a rabbit hole researching what the *actual* best practice is for this scenario. The result? What I call the **"Bullet Method"** - a targeted, surgical approach to removing sensitive data from Git history without destroying everything you've built.

This guide is the outcome of that research and learning experience. Whether you're dealing with API keys, passwords, tokens, or subscription IDs, you need a proper incident response plan that:

- Addresses the security breach immediately
- Removes the sensitive data surgically (not with a nuclear option)
- Preserves your legitimate commit history
- Prevents the same mistake from happening again

Let's dive into how to handle this professionally and effectively.

---

## 🔥 Immediate Actions

### 1. Assume Breach - Rotate Credentials IMMEDIATELY

- [ ] Rotate **ALL** exposed credentials (API keys, passwords, tokens, certificates)
- [ ] Alert security team/incident response team
- [ ] Document when the commit was pushed
- [ ] Follow your organisation's incident response policy

**⚠️ Don't wait for git cleanup - rotate first, clean later**

---

## 🛠️ Remediation Process

### Step 1: PURGE (The "Bullet")

Use a dedicated purging tool like `git filter-repo` to clean the sensitive data from all commits.

#### Install

```bash
pip install git-filter-repo
```

#### Remove Files

```bash
# Remove specific file from entire history
git filter-repo --path secrets.env --invert-paths

# Remove files by pattern
git filter-repo --path-glob '*.key' --invert-paths
```

#### Replace Sensitive Strings

```bash
# Create replacement file
echo "API_KEY_12345==>REDACTED" > replacements.txt
echo "subscription-id==>xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx" >> replacements.txt

# Apply replacements
git filter-repo --replace-text replacements.txt
```

---

### Step 2: **Optional** SQUASH (The "Cleanup")

*I used this option to tidy up my remote repository commit history after purging the sensitive data.*

Then, use `git rebase -i` on your newly cleaned history to squash it into a single, simple commit.

```bash
# Interactive rebase to squash commits
git rebase -i --root

# In the editor, change 'pick' to 'squash' (or 's') for all commits except the first
# Save and close, then edit the commit message

# Force push cleaned history
git push origin main --force-with-lease
```

---

## 📞 Contact GitHub Support

### When to Contact

- Public repository with exposed secrets
- Need cache purge from GitHub servers
- Forks exist that need attention

### How to Contact

1. Go to: <https://support.github.com/contact>
2. Select: **Security** → **Sensitive Data Exposure**
3. Provide:
   - Repository URL
   - Commit SHAs with sensitive data
   - Type of data exposed
   - Actions already taken

**Response time:** Usually 24-48 hours

---

## 📋 Complete Response Workflow

### Phase 1: Immediate (0-15 min)

1. Rotate ALL exposed credentials
2. Alert security team
3. Make repository private (if public)

### Phase 2: Containment (15-60 min)

1. Run git filter-repo to remove sensitive data
2. Squash commits to clean up history
3. Force push cleaned history with `--force-with-lease`
4. Contact GitHub Support (if public repo)

### Phase 3: Verification (1-4 hours)

1. Verify data removed: `git log --all --full-history -- path/to/file`
2. Check GitHub web interface
3. Monitor for unauthorised access

### Phase 4: Team Coordination (1-24 hours)

1. Notify all collaborators to re-clone
2. Update CI/CD with new credentials
3. Ensure no local copies with old history

---

## 🛡️ Prevention

### Pre-Commit Hooks

```bash
pip install detect-secrets

cat > .git/hooks/pre-commit << 'EOF'
#!/bin/bash
detect-secrets scan
if [ $? -ne 0 ]; then
    echo "❌ Secrets detected! Commit blocked."
    exit 1
fi
EOF

chmod +x .git/hooks/pre-commit
```

### .gitignore

```gitignore
# Credentials
*.key
*.pem
.env
.env.*
!.env.example
secrets.yml
*_credentials.json

# Cloud configs
.azure/
.aws/
.gcloud/

# Terraform
*.tfstate
*.tfstate.*
.terraform/
*.tfvars
!*.tfvars.example
```

### GitHub Secret Scanning

Enable in: Settings → Security → Secret scanning

---

## 🎯 Key Takeaways

✅ Rotate credentials FIRST - assume breach immediately  
✅ Git cleanup ≠ Security - history rewrite doesn't undo exposure  
✅ Contact GitHub for cache purge on public repos  
✅ Team coordination is critical - everyone must re-clone  
✅ Prevention is everything - set up guardrails before incidents  

---

**Remember:** The best incident response is the one you never need! 🛡️
---

## 💭 Final Thoughts

I call this the **"Bullet Method"** because using a bullet to shoot down a single file is always better than nuking the entire repo. I discovered this method after nuking one of my own repos over a subscription ID leak. I've never been in this situation in a live production environment, which made me question: *What's actually best practice in this scenario?* And it's safe to say, nuking the entire repo's commits like a lone ranger isn't the answer! 😂

**Key takeaways:**

- **Prevention is always better than reaction** - secret scanning is a must in ALL production environments
- **Mandatory pull requests and branch protection** - No one should be able to commit to main without someone reading it first. Direct commits to main branches should be blocked!
- **Never commit when tired!** (Learned that one the hard way)
- Thank the lord it was only a subscription ID in my own personal repo

However, these things **CAN happen**, and it's our job as professionals to mitigate that risk as best as possible. If it still happens, be sure to have a plan in place on how you respond to the issue.

That's the great thing about labs - they put you into scenarios you don't think about day-to-day, or simply provoke thought. I went down the rabbit hole a bit on this one but loved it. Hope you find this useful! 🚀
