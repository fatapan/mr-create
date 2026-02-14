---
name: mr-create
description: Create a GitLab Merge Request with predefined assignee, configurable reviewer, and description template. Auto-generates change description from git diff.
argument-hint: "[source-branch] [target-branch] [reviewer-username] [task|issue] [fast|thinking]"
context: fork
---

# GitLab Merge Request Creator

Create a GitLab MR with auto-generated description from git changes.

## Configuration

Read from `.claude/skills/mr-create/gitlab_info.json`:
```json
{
    "Token": "your-gitlab-token",
    "Username": "your-gitlab-username",
    "Password": "your-gitlab-password",
    "Assignee": "assignee@ecquaria.com"
}
```

Store in variables:
```bash
GITLAB_TOKEN=$(jq -r '.Token' .claude/skills/mr-create/gitlab_info.json)
GITLAB_USERNAME=$(jq -r '.Username' .claude/skills/mr-create/gitlab_info.json)
GITLAB_PASSWORD=$(jq -r '.Password' .claude/skills/mr-create/gitlab_info.json)
GITLAB_ASSIGNEE=$(jq -r '.Assignee' .claude/skills/mr-create/gitlab_info.json)
```

## Authentication Methods (Priority Order)

1. **Token (Preferred)**: `export GLAB_TOKEN=$GITLAB_TOKEN`
2. **Inline URL**: `git push https://oauth2:$GITLAB_TOKEN@host:port/repo.git <branch>`
3. **Username/Password**: `git push https://$GITLAB_USERNAME:$GITLAB_PASSWORD@host:port/repo.git <branch>`

## Input Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `source-branch` | `git branch --show-current` | Source branch for MR |
| `target-branch` | `develop` or `master` | Target branch for MR |
| `reviewer-username` | `liumeng` | reviewer (email: `<user>@ecquaria.com`) |
| `taiga-type` | `task` | taiga link type: `task` or `issue` |
| `description-mode` | `thinking` | `fast` (commit msgs) or `thinking` (review code) |

## MR Settings

- **Assignee**: `$GITLAB_ASSIGNEE`
- **reviewer**: `<reviewer>@ecquaria.com`
- **Remove source branch**: Enabled
- **Squash commits**: Enabled

## Execution Steps

### Step 1: Parse Parameters

Extract from user input, use defaults if not provided.

### Step 2: Gather Information

```bash
# Get commits
git log --oneline -10
git log origin/<target>..<source> --pretty=format:"%h - %s%n%b"

# Get diff (for thinking mode)
git diff origin/<target>...<source>

# Fetch branches with authentication
git fetch https://oauth2:$GITLAB_TOKEN@pd-gitlab.toppanecquaria.com:10080/agile-gov/be/$(basename $(pwd)).git <source> || \
git fetch https://$GITLAB_USERNAME:$GITLAB_PASSWORD@pd-gitlab.toppanecquaria.com:10080/agile-gov/be/$(basename $(pwd)).git <source>

# Check Conflicts
git merge origin/<target> --no-commit --no-ff 2>&1 || true
git merge --abort 2>/dev/null || true
```

### Step 3: Generate Title

Format: `[type]: brief description TG-xxxx`
Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

### Step 4: Determine Type

| Commit Type | Checkbox |
|-------------|----------|
| `fix` | Bug Fix |
| `feat`, `feature` | Feature |
| `refactor` | refactoring |
| `docs` | Documentation |
| `test` | Tests |

### Step 5: Generate Description

**Fast mode** - Use commit titles directly (remove TG-xxxx):

```markdown
## Description of Changes

feat(api): some feature description
```

**Thinking mode** - Review and summarize:

```markdown
## Description of Changes

### Summary
1-2 sentence overview.

### Modified Files
- `path/file1` - Brief description
- `path/file2` - Brief description

### Key Changes
1. **Feature**: Description
2. **Bug Fix**: Description

### Technical Details
- X files modified, Y lines added
- No database changes
```

### Step 6: Generate taiga Link

Extract TG-XXXX from commits, construct link based on `taiga-type`:

- Task: `https://taiga.ecquaria.org/project/tecq-agp/task/{number}`
- Issue: `https://taiga.ecquaria.org/project/tecq-agp/issue/{number}`

```markdown
## taiga Number and link
Part of [TG-8843](https://taiga.ecquaria.org/project/tecq-agp/issue/8843)
```

### Step 7: Create MR

```bash
export GLAB_TOKEN=$GITLAB_TOKEN

glab mr create \
  --title "$TITLE" \
  --description "$DESCRIPTION" \
  --assignee "$GITLAB_ASSIGNEE" \
  --reviewer "$reviewer@ecquaria.com" \
  --source-branch "$SOURCE" \
  --target-branch "$TARGET" \
  --remove-source-branch \
  --squash-before-merge
```

### Step 8: Output

```markdown
Merge Request created successfully!

MR Details:
- Title: <title>
- Branch: <source> -> <target>
- URL: <mr-url>
- Assignee: <assignee>
- reviewer: <reviewer>
```

## Forbidden Operations (CRITICAL)

**NEVER** modify project git remotes:
```bash
# DO NOT USE
git remote add ...
git remote set-url ...
git remote remove ...
git config remote.origin.url ...
```

Use inline URLs instead: `git push https://USER:PASS@host/repo.git <branch>`

## Error Handling

1. **Auth failed**: Check credentials in `gitlab_info.json`
2. **Branch not found**: Ask user for correct branch
3. **Conflicts**: Warn user, uncheck "No conflict" in checklist
4. **Invalid params**: Default to `task` and `thinking` modes

## Best Practices

1. Read credentials from JSON before any git/glab operations
2. Use Token preferred, Username/Password as fallback
3. Verify target branch before creating MR
4. Include taiga number in title and description
5. Check for Conflicts before creating MR
6. Use `fast` mode for quick MR, `thinking` for detailed review
