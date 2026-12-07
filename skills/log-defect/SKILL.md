---
name: log-defect
description: Verify and record a UNITE defect or improvement idea in the team's private GitHub repository dkfz-unite/unite-tracking (epics "Known Issues" #37, "Improvements and Ideas" #35, "Tech Debt" #5), as an epic checklist item or a labeled issue, keeping security-sensitive findings out of the public repositories. Use when a bug, security weakness or improvement is found or reported, or when asked to log, file or track an issue.
---

# Log a defect or improvement

All dkfz-unite repositories are **public**. Defects and ideas are tracked only in
the private GitHub repository `dkfz-unite/unite-tracking`. Use the GitHub MCP
tools or `gh` (`-R dkfz-unite/unite-tracking`).
Rules: `unite-meta/AGENTS.md`, "Track defects".

| Kind | Epic | Epic label | Issue type and label |
| --- | --- | --- | --- |
| Defect (wrong behavior, missing cleanup, broken path) | [Known Issues](https://github.com/dkfz-unite/unite-tracking/issues/37) (37) | `known-issue` | Bug, `bug` |
| Planned change, refactoring, idea, design direction | [Improvements and Ideas](https://github.com/dkfz-unite/unite-tracking/issues/35) (35) | `improvement` | Task, `task` |
| Technical debt | [Tech Debt](https://github.com/dkfz-unite/unite-tracking/issues/5) (5) | `tech-debt` | Task, `task` |

Extra labels: `security` for security-relevant issues, `critical` when the
owner says so (or for clear data exposure).

## Checklist item or issue

Keep it simple. By default, add the item as a checklist line in the epic's
description: `- [ ] <Component>: <what> (<short note>)`. Create a separate
issue only when the item needs its own description: a verified defect with its
code path, effect and fix, a security finding, or a task the owner wants to
discuss. Then list it in the epic's checklist as `- [ ] #<number>`. Do not
create sub-issues or set a parent; the owner does that when needed.

## Steps

1. **Search first** for an existing issue or checklist item on the same area
   (`search_issues` or `gh issue list -R dkfz-unite/unite-tracking --search`,
   and the epic's checklist). Extend it instead of creating a duplicate.
2. **Verify in code** before logging: read the actual path end to end (caller,
   endpoint, service, consumer). Note what is verified and what is inferred.
   Do not log unverified suspicions as bugs.
3. **Security-sensitive findings** (access-control gaps, unauthenticated
   endpoints, data exposure, exploitable configuration):
   - never write them into a public repository file, commit message, pull
     request or public doc, not even as a neutral note;
   - tell the owner in the conversation and wait for confirmation;
   - until confirmed, keep them only in the untracked local file
     `security-review-pending.md` in the workspace root (not a Git repository);
     after logging, move the entry to its "logged" list with the issue number.
4. **Ask the owner** whether it is a bug, intended behavior or an idea, when
   that is not obvious. Intended behavior is documented, not logged.
5. **Record it.**
   - *Checklist item*: edit the epic's description and append the line to its
     checklist (`issue_write` `update` with the full new body, or
     `gh issue edit <epic> --body-file`). Keep the rest of the body unchanged.
   - *Separate issue*: create it with
     - the **type** (Bug or Task) through `issue_write` (`type` field); if the
       tool cannot set it, rely on the labels;
     - the **labels**: type label (`bug` or `task`), epic label
       (`known-issue`, `improvement` or `tech-debt`), and `security` /
       `critical` where they apply;
     - this description structure:
       - **Current behavior**: repository, files, classes and endpoints
         involved; what happens.
       - **Effect**: the concrete consequence for users or data.
       - **Expected** (owner, date): the confirmed intended behavior.
       - **Fix** (or fix options): where and how, as a suggestion.
       - Related issues by number; end with
         `Tracked in [<Epic>](https://github.com/dkfz-unite/unite-tracking/issues/<epic>).`
     
     Then add `- [ ] #<number>` to the epic's checklist.
   
   Title format: `<Component>: <what is wrong>`, e.g. `Identity: login does not
   update LastActive`.
6. **Update the docs** where behavior is described: the component `AGENTS.md`
   or shared topic document may reference the issue as
   `dkfz-unite/unite-tracking#<number>` (a bare `#<number>` links to the public
   repository's own issues) next to a neutral description of current behavior
   (never for security findings). Record owner decisions made while discussing
   the issue.
7. **Report** the issue number and link, or the epic link for a checklist item,
   to the user.

## Notes

- One issue per independent defect; group only small related defects of one
  component when the owner prefers.
- When an item is done, tick it in the epic's checklist and close its issue, if
  any, with a state reason.
- Do not fix a logged issue unless the task asks for it.
