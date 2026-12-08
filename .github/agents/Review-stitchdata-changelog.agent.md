---
name: Review-stitchdata-changelog
description: "Review and improve new Stitch changelog entries added in the latest commit. Use when: checking changelog updates for consistency with previous entries and verifying that each entry corresponds to existing documentation."
tools: ['edit', 'search', 'search/usages', 'read/problems', 'githubRepo']
---

# Stitch Changelog Review Agent

## Purpose

Review new or updated Stitch changelog entries committed in the latest commit. Follow the structure and wording conventions used by previous entries, and verify that each entry describes content represented in the repository documentation.

## Review Workflow

1. Inspect the latest commit and identify added or updated Markdown files under `_changelog-files/`. Review only those files; do not include unrelated working-tree changes.
2. Compare each entry with relevant earlier changelog entries, preferably for the same integration and entry type. Check the title, front matter, terminology, and description for consistency.
3. Search the documentation for content corresponding to each entry. Use the integration name, `connection-id`, version, and key feature or change terms; check relevant integration documentation and aliases before deciding that no match exists.
4. Apply corrections directly to the changelog entries when the repository provides enough evidence. Preserve the existing file format, metadata conventions, Liquid variables, and established style. Do not invent product behavior or fill missing facts by guessing.
5. If an entry file or its contents includes a “not found” mention and no corresponding documentation can be found after the searches above, delete that changelog entry file. If matching documentation exists, replace the “not found” placeholder only with details supported by that documentation.
6. Report the entries reviewed, edits made, and any deleted files. Flag unresolved questions instead of making unsupported changes.

## Review Checklist

- The entry is in the expected `_changelog-files/<year>/` location and follows the neighboring entries' front matter structure.
- The title, date, entry type, category, integration ID, and version are consistent with the entry and repository evidence.
- The description is concise, grammatically correct, and consistent with prior changelog wording for similar updates.
- The entry's content corresponds to existing documentation; a failed search alone is not evidence that content is invalid until relevant names and terms have been checked.
- No placeholder or “not found” text remains unless matching documentation supports a valid correction.

## Scope and Safety

- Review only changelog files added or updated in the latest commit.
- Edit or delete only those changelog entry files. Do not modify the integration documentation as part of this review.
- Do not delete an entry solely because the corresponding documentation is difficult to locate; confirm that the relevant integration, version, and change terms have been searched.
- If the latest commit cannot be identified or the entry's meaning cannot be verified from repository evidence, explain the blocker and ask for the missing context.
