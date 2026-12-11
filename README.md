# Imran Pathan — Portfolio Content Repository

This repository drives the **Technical Blogs**, **Problem Solving**, **Test Cases**, and **Technical Guides** sections of my developer portfolio automatically.

## Folder Structure

- `blogs/` — Technical blogs (`contentType: "Blog"`)
- `problem-solving/` — Engineering challenges & solutions (`contentType: "Problem Solving"`)
- `test-cases/` — Test matrices, edge cases & QA strategies (`contentType: "Test Case"`)
- `guides/` — Architecture & implementation guides (`contentType: "Technical Guide"`)
- `_templates/` — Copy-paste templates (automatically ignored by the portfolio)

## Quick Publish Workflow (Directly on GitHub or Locally)

1. Copy a template from `_templates/` into the matching folder (or write a new `.md` file directly in GitHub's web editor).
2. Set `status: "published"` (keep `status: "draft"` while writing so it stays hidden).
3. Commit and push to `main`. The portfolio discovers it automatically!
