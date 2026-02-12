# MR Create Skill

Automatically creates a GitLab Merge Request with predefined settings.

## Usage

```bash
# Create MR with default settings (target: develop, reviewer: liumeng, taiga-type: task, mode: thinking)
/mr-create

# Create MR with specific target branch
/mr-create SZ_dev

# Create MR with specific target branch and reviewer
/mr-create SZ_dev john

# Create MR with task link and detailed description (default)
/mr-create SZ_dev liumeng task

# Create MR with issue link
/mr-create SZ_dev liumeng issue

# Create MR with fast mode (quick, uses commit messages)
/mr-create SZ_dev liumeng task fast

# Create MR with thinking mode (detailed review)
/mr-create SZ_dev liumeng issue thinking
```

## Features

- ✅ Auto-generates MR title from commits (format: `type: description TG-xxxx`)
- ✅ Two description modes:
  - **fast**: Uses commit messages directly (quick mode)
  - **thinking**: Reviews code and generates detailed summary (default)
- ✅ Auto-selects "Type of Change" based on commit type
- ✅ Auto-generates Taiga task/issue link with new URL format
- ✅ Pre-filled assignee: `yichun@ecquaria.com`
- ✅ Configurable reviewer (default: `liumeng@ecquaria.com`)
- ✅ Configurable Taiga link type (default: `task`)
- ✅ Configurable description mode (default: `thinking`)
- ✅ Checks for merge conflicts before creating
- ✅ Enables "Remove source branch when merge"
- ✅ Enables "Squash commits when merge"
- ✅ Pre-checks both checklist boxes:
  - ✅ I have performed a self-review of the code
  - ✅ No conflict with target branch

## Description Mode Comparison

### Fast Mode (`fast`)

Quick mode that directly uses commit messages. Best for:
- Self-explanatory commits
- Quick MR creation
- Small/simple changes

**Example Output**:
```markdown
## Description of Changes

feat(api): import project config TG-8118


### Thinking Mode (`thinking`)

Review mode that analyzes code changes. Best for:
- Complex changes
- Large MRs
- When detailed description helps reviewers

**Example Output**:
```markdown
## Description of Changes

### Summary
This MR adds a new API endpoint to import project configuration from a zip file.

### Modified Files
- `src/.../ProjectController.java` - Added importConfig endpoint
- `src/.../ProjectService.java` - Implemented config parsing logic
- `src/.../UserDomainService.java` - Fixed parameter order

### Key Changes
1. **Import API**: POST /importConfig accepts base64-encoded zip
2. **Config Processing**: Parses 14+ config types
3. **Branch Support**: Imports to specific branches
```

## Description Template

Uses the standard "Request Template.md" format:

```markdown
## Description of Changes
<Content based on mode: fast or thinking>

## Type of Change
- [ ] Bug Fix
- [ ] Feature  ← Auto-selected based on commit type
- [ ] Refactoring
- [ ] Documentation
- [ ] Tests

## Taiga Number and link
Part of [TG-8118](https://taiga.ecquaria.org/project/tecq-agp/task/8118)

## Checklist before review
- [x] I have performed a self-review of the code
- [x] No conflict with target branch
```

## Taiga Link Format

**New URL Format**: `https://taiga.ecquaria.org/project/tecq-agp/{type}/{number}`

- Extracts number from `TG-XXXX` format (e.g., `TG-8118` → `8118`)
- **Task links**: `/task/{number}` - for features, user stories, tasks
- **Issue links**: `/issue/{number}` - for bugs, issues

**Examples**:
- `TG-8118` with `task`: `https://taiga.ecquaria.org/project/tecq-agp/task/8118`
- `TG-123` with `issue`: `https://taiga.ecquaria.org/project/tecq-agp/issue/123`

## Type of Change Mapping

| Commit Prefix | Type of Change |
|---------------|----------------|
| `fix:` | Bug Fix |
| `feat:`, `feature:` | Feature |
| `refactor:` | Refactoring |
| `docs:` | Documentation |
| `test:`, `tests:` | Tests |

## Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| `target-branch` | Target branch for the MR | `develop` |
| `reviewer-username` | GitLab username (without @domain) | `liumeng` |
| `taiga-type` | Taiga link type: `task` or `issue` | `task` |
| `description-mode` | Description mode: `fast` or `thinking` | `thinking` |

## Prerequisites

- `glab` CLI tool must be installed and authenticated
- Current branch must have commits to merge
- Target branch must exist in the remote repository

## Example Output

```
✅ Merge Request created successfully!

📋 MR Details:
- Title: feat(api): import project config TG-8118
- Branch: yichun/SZ_dev_console_TG-8118 → SZ_dev
- URL: https://gitlab.com/agile-gov/be/tecq-be-console/-/merge_requests/1176

👥 Assignee: yichun (yichun@ecquaria.com)
👀 Reviewer: LiuMeng (liumeng@ecquaria.com)

⚙️ Merge Options:
- ✅ Remove source branch when merge
- ✅ Squash commits when merge

🔗 Taiga: task
📝 Description Mode: fast
```
