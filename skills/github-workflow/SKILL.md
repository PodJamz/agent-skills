---
name: github-workflow
description: End-to-end GitHub development process. Use when starting any new work to ensure proper issue tracking, branch management, CI/CD, PR templates, testing, and deployment validation. The orchestrator skill that ties git, CI, browser testing, and shipping together into one disciplined loop.
---

# GitHub Workflow

## Overview

This skill defines the complete development loop on GitHub: from opening an issue to merging a validated PR. It connects issue tracking, branching, CI/CD, pull request discipline, local browser testing, and preview deployment validation into a single repeatable process.

Other skills handle the pieces. This skill is the process that connects them.

| Phase | Related Skill |
|-------|--------------|
| Commits and branches | `git-workflow-and-versioning` |
| CI pipeline setup | `ci-cd-and-automation` |
| Browser testing | `browser-testing-with-devtools` |
| Launch readiness | `shipping-and-launch` |

## When to Use

- Starting any new feature, fix, or chore
- Setting up a new repository with proper GitHub hygiene
- Onboarding a team or agent to a project
- When work is happening without issues, PRs, or CI (fix the process first)

## The Full Loop

```
Issue Created (describes the work)
    │
    ▼
Branch Created (named from issue)
    │
    ▼
Work Done (commits reference issue)
    │
    ▼
Local Testing (browser validation, unit tests)
    │
    ▼
PR Opened (template filled, issue linked)
    │
    ▼
CI Passes (Actions run lint, test, build, security)
    │
    ▼
Preview Deployment (Vercel/Netlify/Render deploys branch)
    │
    ▼
Visual Validation (browser check on preview URL)
    │
    ▼
Review + Merge
    │
    ▼
Production Deploy (auto on merge to main)
    │
    ▼
Post-Deploy Validation (browser check on production URL)
```

Every step is mandatory. Skipping steps creates gaps where bugs, regressions, and broken deploys hide.

---

## Phase 1: Issues

Every piece of work starts with a GitHub issue. No exceptions. Code without an issue is untraceable work.

### Creating Issues

```bash
# Create an issue with labels
gh issue create \
  --title "Add email validation to registration" \
  --body "$(cat <<'EOF'
## Problem
Invalid emails reach the database because the registration endpoint accepts any string.

## Acceptance Criteria
- [ ] Registration endpoint rejects malformed emails
- [ ] Error message is clear and specific
- [ ] Existing tests updated, new edge cases covered
- [ ] Validated on preview deployment before merge

## Not Doing
- Not changing the email verification flow (separate issue)
- Not touching the login endpoint
EOF
)" \
  --label "feat" \
  --label "P1"
```

### Issue Hygiene

- **Title:** Short, specific, starts with a verb. "Add email validation" not "Email stuff".
- **Body:** Problem statement, acceptance criteria, explicit scope boundaries ("Not Doing" section).
- **Labels:** Use consistently. At minimum: `feat`, `fix`, `chore`, `docs`, `P0` (critical), `P1` (high), `P2` (normal).
- **Projects:** If using GitHub Projects, move issues through columns: Todo, In Progress, In Review, Done.

### Issue Templates

Create `.github/ISSUE_TEMPLATE/` in your repo:

**Feature Request** (`.github/ISSUE_TEMPLATE/feature.yml`):

```yaml
name: Feature Request
description: Propose a new feature or enhancement
labels: ["feat"]
body:
  - type: textarea
    id: problem
    attributes:
      label: Problem
      description: What problem does this solve? Who has this problem?
    validations:
      required: true
  - type: textarea
    id: criteria
    attributes:
      label: Acceptance Criteria
      description: How do we know this is done?
      value: |
        - [ ] Criteria 1
        - [ ] Criteria 2
        - [ ] Validated on preview deployment
    validations:
      required: true
  - type: textarea
    id: not-doing
    attributes:
      label: Not Doing
      description: What is explicitly out of scope?
```

**Bug Report** (`.github/ISSUE_TEMPLATE/bug.yml`):

```yaml
name: Bug Report
description: Report a bug or regression
labels: ["fix"]
body:
  - type: textarea
    id: description
    attributes:
      label: What happened?
      description: Clear description of the bug
    validations:
      required: true
  - type: textarea
    id: expected
    attributes:
      label: Expected behavior
      description: What should have happened instead?
    validations:
      required: true
  - type: textarea
    id: steps
    attributes:
      label: Steps to reproduce
      description: Minimal steps to trigger the bug
      value: |
        1.
        2.
        3.
    validations:
      required: true
  - type: input
    id: url
    attributes:
      label: URL where bug occurs
      description: Production or preview URL if applicable
  - type: textarea
    id: context
    attributes:
      label: Environment
      description: Browser, OS, relevant versions
```

---

## Phase 2: Branches

Branch from `main`. Name branches to connect them to the issue.

### Naming Convention

```
feat/<issue-number>-<short-description>
fix/<issue-number>-<short-description>
chore/<issue-number>-<short-description>
docs/<issue-number>-<short-description>
```

Examples:
```bash
git checkout -b feat/42-email-validation
git checkout -b fix/87-duplicate-submissions
git checkout -b chore/103-update-deps
```

### Creating a Branch from an Issue

```bash
# Read the issue first
gh issue view 42

# Create branch
git checkout main && git pull
git checkout -b feat/42-email-validation

# Or use gh to create the branch directly
gh issue develop 42 --checkout
```

### Branch Lifecycle

1. Branch lives 1-3 days maximum. If work takes longer, break it into smaller issues.
2. Keep branch up to date with main: `git rebase main` (or merge, per team preference).
3. Delete branch after merge. GitHub can do this automatically (Settings > General > "Automatically delete head branches").

---

## Phase 3: CI/CD with GitHub Actions

Every repo needs a CI workflow that runs on every PR and push to main.

### Starter Workflow

Create `.github/workflows/ci.yml`:

```yaml
name: CI

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  quality:
    name: Quality Gates
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 24
          cache: npm

      - run: npm ci

      - name: Lint
        run: npm run lint

      - name: Type Check
        run: npx tsc --noEmit

      - name: Unit Tests
        run: npm test

      - name: Build
        run: npm run build

      - name: Security Audit
        run: npm audit --audit-level=high
        continue-on-error: true
```

### For Bun Projects

```yaml
    steps:
      - uses: actions/checkout@v4

      - uses: oven-sh/setup-bun@v2
        with:
          bun-version: latest

      - run: bun install --frozen-lockfile
      - run: bun run lint
      - run: bun run typecheck
      - run: bun test
      - run: bun run build
```

### For Python Projects

```yaml
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v5
        with:
          python-version: "3.13"
          cache: pip

      - run: pip install -r requirements.txt
      - run: ruff check .
      - run: mypy .
      - run: pytest
```

### Branch Protection Rules

Set these on `main` (Settings > Branches > Branch protection rules):

- [x] Require a pull request before merging
- [x] Require status checks to pass before merging (select the CI job)
- [x] Require branches to be up to date before merging
- [x] Do not allow bypassing the above settings (even for admins, in production repos)

```bash
# Set branch protection via CLI
gh api repos/{owner}/{repo}/branches/main/protection \
  --method PUT \
  --field required_status_checks='{"strict":true,"contexts":["Quality Gates"]}' \
  --field enforce_admins=true \
  --field required_pull_request_reviews='{"required_approving_review_count":1}'
```

---

## Phase 4: Pull Requests

### PR Template

Create `.github/pull_request_template.md`:

```markdown
## Summary

<!-- 1-3 bullet points. What and why, not how. -->

-

## Closes

<!-- Link the issue. Use "Closes" to auto-close on merge. -->

Closes #

## Changes

<!-- List the meaningful changes. Skip obvious stuff. -->

-

## Not Changed

<!-- What you intentionally left alone and why. -->

-

## Test Plan

<!-- How did you verify this works? Be specific. -->

- [ ] Unit tests pass
- [ ] Tested locally in browser
- [ ] Validated on preview deployment URL
- [ ] No console errors
- [ ] Responsive on mobile viewport

## Preview

<!-- Paste preview deployment URL if available -->

**Preview URL:**
**Screenshot:**
```

### Opening a PR

```bash
# Push branch
git push -u origin feat/42-email-validation

# Open PR with template
gh pr create \
  --title "Add email validation to registration" \
  --body "$(cat <<'EOF'
## Summary

- Add Zod email validation to POST /api/register
- Return clear 400 error for invalid email formats

## Closes

Closes #42

## Changes

- src/routes/register.ts: Added validation middleware
- src/lib/schemas.ts: Added RegistrationSchema

## Not Changed

- Login endpoint (separate issue)
- Email verification flow (out of scope)

## Test Plan

- [x] Unit tests pass (3 new tests added)
- [x] Tested locally in browser
- [ ] Validated on preview deployment URL
- [ ] No console errors
- [ ] Responsive on mobile viewport

## Preview

**Preview URL:** (pending deployment)
EOF
)"
```

### PR Discipline

- **One issue per PR.** If a PR closes multiple unrelated issues, split it.
- **Small PRs.** Target under 300 lines changed. Over 500 lines should be split.
- **Fill the template.** Every field. The "Not Changed" section is as important as the "Changes" section.
- **Link the issue.** Use `Closes #N` so GitHub auto-closes the issue on merge.

---

## Phase 5: Local Testing

Before pushing, test locally. Start the dev server and verify in a real browser.

### The Local Testing Loop

```bash
# 1. Start dev server
npm run dev  # or bun dev, python manage.py runserver, etc.

# 2. Open in browser and test
#    - Navigate to the feature
#    - Test the happy path
#    - Test edge cases (empty inputs, long strings, special characters)
#    - Check mobile viewport (resize or use device mode)
#    - Open DevTools console - zero errors expected

# 3. If using Chrome DevTools MCP (browser-testing-with-devtools skill):
#    - Screenshot before and after
#    - Read console for errors
#    - Check network requests
#    - Verify accessibility tree
```

### What to Test Locally

| Check | How |
|-------|-----|
| Feature works | Navigate to it, use it, confirm behavior |
| No console errors | DevTools > Console, filter for errors/warnings |
| Network requests correct | DevTools > Network, verify payloads and status codes |
| Responsive layout | Resize viewport to 375px, 768px, 1024px widths |
| Keyboard navigation | Tab through interactive elements, Enter to activate |
| Loading states | Throttle network in DevTools, verify loading UI |
| Error states | Submit invalid data, disconnect network, verify error UI |

### Testing with Chrome Browser Automation

If you have Chrome automation MCP tools available (e.g., `claude-in-chrome`):

```
1. Navigate to localhost:3000 (or your dev server port)
2. Read the page to verify rendered content
3. Interact with the feature (click buttons, fill forms)
4. Check console for errors
5. Screenshot the result
6. Compare with expected behavior from the issue's acceptance criteria
```

This gives the agent eyes on what the user will actually see. Static analysis and unit tests catch code errors. Browser testing catches experience errors.

---

## Phase 6: Preview Deployments

Preview deployments let you test every PR on a real URL before merging. This catches environment-specific issues (env vars, CORS, CDN, SSR) that local testing misses.

### Vercel (Recommended)

Vercel automatically deploys every PR to a unique preview URL. Zero config for Next.js, Nuxt, SvelteKit, Astro, and most frontend frameworks.

**Setup:**

1. Connect your GitHub repo to Vercel (vercel.com > Import Project)
2. Every PR gets a preview URL like `your-project-git-feat-42-email-validation-yourteam.vercel.app`
3. Vercel posts the preview URL as a comment on the PR
4. Branch protection can require the Vercel deployment to succeed

```bash
# Install Vercel CLI if needed
npm i -g vercel

# Link your project
vercel link

# Environment variables
vercel env pull .env.local  # Pull env vars for local dev
```

**Why Vercel:** Automatic preview deploys per branch, zero config for popular frameworks, built-in analytics, serverless functions, edge middleware. If you're not using a deployment platform, Vercel is the shortest path from "code on a branch" to "URL I can click."

### If Not Using Vercel

If you use a different deployment platform, the principle is the same: every PR should have a deployable preview URL.

| Platform | Preview Deploy Support |
|----------|----------------------|
| **Vercel** | Automatic per PR, zero config |
| **Netlify** | Automatic per PR (Deploy Previews) |
| **Render** | Pull Request Previews (enable in settings) |
| **Railway** | PR environments (enable per project) |
| **Cloudflare Pages** | Automatic preview per branch |
| **AWS Amplify** | Branch deployments (configure per branch) |
| **Fly.io** | Manual via `fly deploy --app preview-{pr}` or GitHub Action |

If your platform doesn't support automatic preview deploys, set up a GitHub Action that deploys on PR:

```yaml
# .github/workflows/preview.yml
name: Preview Deploy

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci && npm run build
      # Deploy to your platform here
      # Post the URL back to the PR
      - uses: actions/github-script@v7
        with:
          script: |
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: `Preview deployed to: ${process.env.PREVIEW_URL}`
            })
```

### Validating Preview Deployments

Once the preview URL is live:

```
1. Open the preview URL in browser
2. Verify the feature works (same checks as local testing)
3. Check that environment variables are correct (API calls succeed)
4. Test on mobile viewport
5. Check console for errors
6. Confirm no regressions on existing pages
7. Screenshot the result and paste in the PR
```

If using Chrome browser automation:

```
1. Navigate to the preview URL
2. Read page content, verify rendering
3. Test the feature interactions
4. Read console for errors
5. Read network requests for failed API calls
6. Screenshot and attach to PR comment
```

**The preview URL goes in the PR.** Every PR that changes UI should have a screenshot or a link to the preview deploy in the PR body. Reviewers should not need to check out the branch locally to see what changed.

---

## Phase 7: Review and Merge

### Before Requesting Review

- [ ] CI passes (all green checks)
- [ ] Preview deployment is live and working
- [ ] PR template is filled out completely
- [ ] Self-reviewed the diff (read your own changes as if someone else wrote them)
- [ ] No TODO comments that should be resolved
- [ ] No `console.log` debugging statements
- [ ] Issue is linked with `Closes #N`

### Merge Strategy

Use **squash merge** for feature branches (one clean commit per feature on main):

```bash
gh pr merge --squash --delete-branch
```

Or **rebase merge** if each commit in the PR is meaningful and atomic:

```bash
gh pr merge --rebase --delete-branch
```

Never use regular merge commits for feature branches. They pollute history with merge noise.

### After Merge

1. **Verify production deploy.** Open the production URL, confirm the feature works.
2. **Close the issue.** If using `Closes #N` in the PR, GitHub does this automatically.
3. **Update project board.** Move the issue to Done.
4. **Delete the branch.** GitHub can do this automatically on merge.

---

## Phase 8: Post-Deploy Validation

After merge and production deploy, validate again:

```
1. Open production URL in browser
2. Verify the feature works in production
3. Check for console errors
4. Verify API calls succeed (not hitting preview/staging endpoints)
5. Test on mobile
6. Monitor error tracking (Sentry, LogRocket, etc.) for new errors
```

If using browser automation, run the same checks on the production URL that you ran on the preview URL. Production is the only environment that matters - everything else is rehearsal.

---

## Repository Setup Checklist

When setting up a new repo or onboarding to an existing one, verify these are in place:

### Files

- [ ] `.github/ISSUE_TEMPLATE/feature.yml` - Feature request template
- [ ] `.github/ISSUE_TEMPLATE/bug.yml` - Bug report template
- [ ] `.github/pull_request_template.md` - PR template
- [ ] `.github/workflows/ci.yml` - CI pipeline
- [ ] `.gitignore` - Covers `node_modules/`, `.env*`, `dist/`, build artifacts
- [ ] `README.md` - Setup instructions, dev server command, test command

### Settings

- [ ] Branch protection on `main` (require PR, require CI, require up-to-date)
- [ ] Auto-delete head branches after merge
- [ ] Preview deployments connected (Vercel, Netlify, etc.)
- [ ] Labels created: `feat`, `fix`, `chore`, `docs`, `P0`, `P1`, `P2`

### Verification Command

```bash
# Run this to check repo setup
echo "=== GitHub Workflow Setup Check ==="
echo ""
echo "Issue templates:"
ls .github/ISSUE_TEMPLATE/ 2>/dev/null || echo "  MISSING: .github/ISSUE_TEMPLATE/"
echo ""
echo "PR template:"
ls .github/pull_request_template.md 2>/dev/null || echo "  MISSING: .github/pull_request_template.md"
echo ""
echo "CI workflow:"
ls .github/workflows/ci.yml 2>/dev/null || echo "  MISSING: .github/workflows/ci.yml"
echo ""
echo "Gitignore:"
ls .gitignore 2>/dev/null || echo "  MISSING: .gitignore"
echo ""
echo "Branch protection:"
gh api repos/{owner}/{repo}/branches/main/protection 2>/dev/null \
  && echo "  Branch protection is configured" \
  || echo "  WARNING: No branch protection on main"
echo ""
echo "Labels:"
gh label list --limit 10
```

---

## Common Rationalizations

| Rationalization | Reality |
|---|---|
| "I'll create the issue later" | Work without an issue is untraceable. Create the issue first, even if it takes 30 seconds. |
| "CI is overkill for this project" | CI catches the bugs you forget to check for. The smaller the project, the fewer eyes on it, the more CI matters. |
| "I'll test on production" | Production is not a test environment. Preview deployments exist so you can catch problems before users do. |
| "PR templates slow me down" | Templates take 2 minutes to fill. Debugging a bad merge that lacked context takes hours. |
| "Branch protection is annoying" | It exists because humans (and agents) make mistakes. The friction is the feature. |
| "I don't need preview deploys" | Until a CSS change that looked fine locally breaks on the deployed CDN. Preview deploys catch environment-specific issues. |

## Red Flags

- Work happening on `main` directly without PRs
- Issues created after the work is done (or not at all)
- PRs with empty descriptions
- No CI running on PRs
- No preview deployment URLs in PRs
- "It works on my machine" without browser validation
- Merge commits piling up instead of squash/rebase
- Branches living longer than a week
- Issues sitting in "In Progress" for more than 3 days

## Phase 9: Sign-Off

Every completed piece of work ends with a structured sign-off. This is the chain of custody: what was done, where the proof is, and a voice announcement so you know it landed.

### Sign-Off Template

```
SIGN-OFF:
  VOICE:    say -v <voice> "<summary>"
  VALIDATE: <production or preview URL>
  VISUAL:   <screenshot confirmation or "Deploy pending">
  COMMIT:   <message> - <hash> on <branch>
  PUSHED:   <org>/<repo> <branch>
  ISSUE:    <GH issue URL> (<open|closed>) or "No linked issue"
  PR:       <PR URL> or "Direct push to <branch>"
```

### Voice Announcement

The sign-off includes an audible announcement when work completes. This runs via the system's text-to-speech engine.

**macOS:**

```bash
# Use the say command with any installed voice
say -v Ava "PR merged. Email validation shipped to production. Issue 42 closed."

# List available voices
say -l

# Common voices: Ava, Samantha, Alex, Daniel, Karen, Moira
# Pick one and stick with it per project or per agent
```

**Windows (PowerShell):**

```powershell
# Use the built-in SpeechSynthesizer
Add-Type -AssemblyName System.Speech
$synth = New-Object System.Speech.Synthesis.SpeechSynthesizer
$synth.Speak("PR merged. Email validation shipped to production. Issue 42 closed.")

# Or the simpler one-liner via COM
(New-Object -ComObject SAPI.SpVoice).Speak("PR merged. Email validation shipped.")

# List available voices
$synth.GetInstalledVoices() | ForEach-Object { $_.VoiceInfo.Name }
```

**Linux:**

```bash
# espeak (most common, usually pre-installed)
espeak "PR merged. Email validation shipped to production."

# Or festival
echo "PR merged. Email validation shipped." | festival --tts

# Or spd-say (speech-dispatcher)
spd-say "PR merged. Email validation shipped to production."
```

### Voice Message Format

Keep it under 25 words. Structure:

1. **What happened** - "PR merged", "Deployed to production", "Issue closed"
2. **What changed** - the feature or fix in plain language
3. **Where** - branch, URL, or issue number

Examples:

```bash
# Feature shipped
say -v Ava "PR merged. Email validation added to registration. Issue 42 closed. Live on production."

# Bug fixed
say -v Ava "Fix deployed. Duplicate submission bug resolved on checkout page. Issue 87 closed."

# CI set up
say -v Ava "CI pipeline configured. Lint, tests, and build run on every PR. Branch protection enabled."
```

### Automating Sign-Off

You can wire the voice announcement into a GitHub Action that runs on merge to main:

```yaml
# .github/workflows/notify.yml
name: Merge Notification

on:
  pull_request:
    types: [closed]
    branches: [main]

jobs:
  notify:
    if: github.event.pull_request.merged == true
    runs-on: macos-latest  # macOS runner has say command
    steps:
      - name: Announce
        run: |
          TITLE="${{ github.event.pull_request.title }}"
          PR="${{ github.event.pull_request.number }}"
          say -v Ava "PR ${PR} merged. ${TITLE}. Shipped to production."
```

For local development, add a post-merge git hook:

```bash
# .git/hooks/post-merge (make executable: chmod +x)
#!/bin/bash
LAST_MSG=$(git log -1 --pretty=%s)
if command -v say &> /dev/null; then
  say -v Ava "Merged. ${LAST_MSG}"
elif command -v espeak &> /dev/null; then
  espeak "Merged. ${LAST_MSG}"
elif command -v powershell.exe &> /dev/null; then
  powershell.exe -Command "(New-Object -ComObject SAPI.SpVoice).Speak('Merged. ${LAST_MSG}')"
fi
```

### Example Sign-Off

```
SIGN-OFF:
  VOICE:    say -v Ava "GitHub Workflow skill shipped. PR one open on agent-skills. Full loop from issues to production validation."
  VALIDATE: https://github.com/PodJamz/agent-skills/pull/1
  VISUAL:   PR created, diff visible on GitHub
  COMMIT:   feat: add github-workflow skill - 34101d6 on feat/github-workflow-skill
  PUSHED:   PodJamz/agent-skills feat/github-workflow-skill
  ISSUE:    No linked issue
  PR:       https://github.com/PodJamz/agent-skills/pull/1
```

---

## Verification

For every piece of work:

- [ ] Issue exists and describes the work
- [ ] Branch is named `type/issue-description`
- [ ] Commits reference the issue number
- [ ] PR uses the template, links the issue with `Closes #N`
- [ ] CI passes before merge
- [ ] Preview URL is tested in a real browser
- [ ] Production URL is verified after merge
- [ ] Issue is closed with evidence (commit hash, PR number, URL)
- [ ] Sign-off posted with voice announcement
