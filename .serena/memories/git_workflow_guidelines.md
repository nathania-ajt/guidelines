# Quick Start Workflow

## Step 1: Check for Linear Issue
**ALWAYS ask first**: "Is there a Linear issue for this task?"

- **If YES** → Follow Linear-integrated workflow (Step 2A)
- **If NO** → Ask: "Should we create a Linear issue?"
  - If YES → Create issue first (read `.serena/memories/ai_forge_guideline.md`), then proceed
  - If NO → Use standard GitHub workflow (Step 2B)

## Step 2A: Linear-Integrated Workflow
1. **Create branch** named exactly as Linear issue ID: `AI-123`
2. **Work on your changes** in the branch
3. **Push branch to remote** (`git push origin AI-123`)
4. **Create PR to develop** with magic words in description (see Magic Words section)
5. **Get review and merge** → Linear issue moves to "In Review"
6. **Create PR from develop to main** (for production deployment)
7. **Merge to main** → Linear issue moves to "Burned" (completed)

## Step 2B: Standard GitHub Workflow (No Linear Issue)
1. **Create branch** using conventional prefixes: `fix/`, `feat/`, `chore/`, `docs/`, `refactor/`, `hotfix/`
2. **Work on your changes** in the branch
3. **Push branch to remote** (`git push origin branch-name`)
4. **Create PR to develop**
5. **Get review and merge**
6. **Create PR from develop to main** (for production deployment)

---

# Branch Strategy

We use a **two-branch setup**:
- **`develop`** - Staging branch (source of truth for active development)
- **`main`** - Production branch (stable, tested code only)

## Critical Rule: Pull Request Policy
**Never push directly to develop or main branches.** Always create pull requests.

**Standard Flow:**
- Feature branches → `develop` (via PR)
- `develop` → `main` (via PR for production releases)

## Exception: Emergency Hotfixes
**These rules ONLY apply to critical production issues:**

1. Create hotfix branch from main: `git checkout -b hotfix/critical-bug-fix`
2. Fix the issue and push hotfix branch
3. **Direct push to main is acceptable** for immediate production deployment
4. **PR is still required** afterward: Create PR from hotfix branch for review and documentation
5. Merge hotfix changes back to develop to keep branches in sync

---

# Pull Request template

## General Rule
1. All pull requests should follow the provided template
2. Pull request content should be honest, grounded, true-to-life, and not exaggerated (hyperbolic) to avoid any false positives.

## PR Template
```markdown
## TLDR

<!-- Add a brief description of what this pull request changes and why and any important things for reviewers to look at -->

## Dive Deeper

<!-- more thoughts and in-depth discussion here -->

## Reviewer Test Plan

<!-- when a person reviews your code they should ideally be pulling and running that code. How would they validate your change works and if relevant what are some good classes of example prompts and ways they can exercise your changes -->

## Linked issues / bugs

<!--
Link to any related issues (linear or github) or bugs.

**If this PR fully resolves the issue, use one of the following keywords to automatically close the issue when this PR is merged:**

- Closes <issue_number>
- Fixes <issue_number>
- Resolves <issue_number>

*Example: `Resolves AI-123` or `Resolves AI-123, AI-124`*

**If this PR is only related to an issue or is a partial fix, simply reference the issue with the following keywords:**

- Related to <issue_number>
- Part of <issue_number>

*Example: `This PR related to AI-123` or `This PR related to AI-123, AI-124`*
-->

/gemini review
<!-- Triggers Gemini Code Assist to review the pull request -->
```

---

# Linear and GitHub Integration

Our team's Linear is integrated with GitHub, enabling automatic status updates when PR events occur.

## Branch Naming for Linear Issues

**Format**: Use the exact Linear issue identifier as branch name
- **Example**: Issue `AI-123` → Branch name `AI-123`
- **Result**: Automatic linking between Linear issue and GitHub PR

## Magic Words in PR Descriptions

Magic words **must be included in the PR description** (not comments) to control Linear issue status updates.

### Closing Magic Words
**Effect**: Moves issue to "In Progress" when pushed, "Done" when merged to default branch
```markdown
close, closes, closed, closing
fix, fixes, fixed, fixing
resolve, resolves, resolved, resolving
complete, completes, completed, completing
```

### Non-Closing Magic Words
**Effect**: Links PR but doesn't auto-close issue when merged
```markdown
ref, refs, references
part of, related to, contributes to
toward, towards
```

## Linking Multiple PRs to One Issue
- Multiple PRs can link to the same Linear issue
- Issue status updates only when **ALL linked PRs** reach required state
- Example: 2 PRs linked to 1 issue → both must be merged before status changes

---

# Automatic Status Updates

## When PR is Created/Updated on Develop Branch:
- **Draft PR opened** → Linear issue moves to `In Progress`
- **PR merged** → Linear issue moves to `In Review`

## When PR is Merged on Main Branch:
- **PR merged** → Linear issue moves to `Burned` (completed)

**Note**: "Burned" means the issue is fully completed and deployed to production.

---

# Branch Naming Conventions

## With Linear Issues:
- Use exact issue ID: `AI-123`, `DES-456`, `ENG-789`

## Without Linear Issues:
Use conventional prefixes:
- `fix/` - Bug fixes
- `feat/` - New features
- `chore/` - Maintenance tasks
- `docs/` - Documentation updates
- `refactor/` - Code restructuring
- `hotfix/` - Emergency production fixes

## Examples:
```bash
# Linear issues
git checkout -b AI-123
git checkout -b DES-456

# Standard branches
git checkout -b fix/login-validation-error
git checkout -b feat/user-dashboard
git checkout -b docs/update-api-guide
```

---

# Accessing Gemini Review Details

## Get Inline Comments via GitHub API
```bash
# Get review IDs
gh api repos/{owner}/{repo}/pulls/{pr}/reviews | jq '.[] | select(.user.login == "gemini-code-assist[bot]") | .id'

# Get inline comments for a specific review (using a review_id from above)
gh api repos/{owner}/{repo}/pulls/{pr}/reviews/{review_id}/comments
```

**Key**: Use `/reviews/{review_id}/comments` for detailed inline feedback with file paths, line numbers, and code suggestions.

---

# Decision Tree Summary

```
Has Linear Issue?
├─ YES → Branch: AI-123 → PR with magic words → Auto status updates
└─ NO → Should create issue?
   ├─ YES → Create issue first → Follow Linear workflow
   └─ NO → Branch: feat/fix/etc → Standard PR workflow
```
