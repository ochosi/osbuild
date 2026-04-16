# GitHub History Archive

This directory contains an archive of all GitHub issues and pull requests for the osbuild/osbuild repository, saved as markdown files for easy browsing and searching.

## Structure

```
history/
├── issues/
│   ├── open/           # Currently open issues
│   └── closed/         # Closed issues
├── pull-requests/
│   ├── open/           # Currently open pull requests
│   ├── merged/         # Merged pull requests
│   └── closed/         # Closed (but not merged) pull requests
├── metadata.json       # Summary statistics and metadata
└── README.md          # This file
```

## File Format

Each issue and pull request is saved as a markdown file with:

- **YAML frontmatter**: Structured metadata (number, title, state, author, dates, labels, URL)
- **Description**: Original issue/PR description
- **Discussion**: All comments in chronological order
- **Reviews**: PR reviews (for pull requests only)

### Example Issue File

```markdown
---
type: issue
number: 123
title: "Fix build error on Fedora 39"
state: closed
author: username
created: 2024-01-15T10:30:00Z
updated: 2024-01-16T14:20:00Z
closed: 2024-01-17T09:15:00Z
labels: ["bug", "fedora"]
url: https://github.com/osbuild/osbuild/issues/123
---

# Issue #123: Fix build error on Fedora 39

**Author**: @username
**Created**: January 15, 2024 at 10:30 AM UTC
**Status**: Closed
**Labels**: `bug`, `fedora`

## Description

[Original issue description...]

---

## Discussion

### Comment by @reviewer on January 15, 2024 at 02:45 PM UTC

[Comment content...]

---

*Archived from: https://github.com/osbuild/osbuild/issues/123*
```

## Generating the Archive

The archive is generated using the `tools/fetch-github-history` script:

```bash
# Fetch everything (issues and PRs)
./tools/fetch-github-history

# Fetch only issues
./tools/fetch-github-history --only-issues

# Fetch only open items
./tools/fetch-github-history --state open

# Fetch to a different directory
./tools/fetch-github-history --output ./archive

# Dry run (see what would be fetched)
./tools/fetch-github-history --dry-run

# Verbose output
./tools/fetch-github-history --verbose
```

### Requirements

- Python 3.6+
- `requests` library: `pip install requests`
- GitHub personal access token set in `GITHUB_TOKEN` environment variable

### Generating a Token

1. Go to https://github.com/settings/tokens
2. Click "Generate new token" → "Generate new token (classic)"
3. Give it a descriptive name (e.g., "osbuild-history-fetch")
4. Select scopes: `repo` (for private repos) or `public_repo` (for public repos only)
5. Click "Generate token"
6. Copy the token and set it as an environment variable:
   ```bash
   export GITHUB_TOKEN="your_token_here"
   ```

## Metadata

The `metadata.json` file contains summary information about the archive:

```json
{
  "repository": "osbuild/osbuild",
  "fetched_at": "2024-01-20T15:30:00Z",
  "stats": {
    "total_issues": 289,
    "open_issues": 45,
    "closed_issues": 244,
    "total_prs": 2104,
    "open_prs": 12,
    "merged_prs": 1987,
    "closed_prs": 105,
    "api_calls_made": 125
  }
}
```

## Searching the Archive

Since all files are plain markdown with frontmatter, you can use standard tools to search:

```bash
# Find all issues with a specific label
grep -r "labels.*bug" history/issues/

# Find all PRs by a specific author
grep -r "author: username" history/pull-requests/

# Search for specific content
grep -r "systemd" history/

# Count open issues
find history/issues/open -name "*.md" | wc -l
```

## Updating the Archive

To update the archive with new issues and PRs, simply re-run the script. The script will:

- Fetch all current data from GitHub
- Overwrite existing files with updated data
- Add new issues/PRs that didn't exist before

Note: The script does not have incremental update capability yet, so it will re-fetch everything.

## Version Control Considerations

The `history/` directory can be committed to git, but consider:

- **Size**: With thousands of PRs, this can be large (estimated 50-100MB+)
- **Churn**: Updating the archive creates many file changes
- **Alternatives**:
  - Add `history/` to `.gitignore` and store externally
  - Use Git LFS for large files
  - Generate on-demand rather than committing

## License

This archive contains data from GitHub's API. The content belongs to the original authors and contributors. See individual files for attribution.
