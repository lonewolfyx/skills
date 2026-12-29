# PR Body Template

The default body follows the lonewolfyx-workflows/github-workflows PR template (<https://github.com/lonewolfyx-workflows/github-workflows/blob/main/.github/PULL_REQUEST_TEMPLATE.md>).
Keep the three headings exactly as written. If the target repository has its own `.github/PULL_REQUEST_TEMPLATE.md`, fill that template's headings instead.

## Default Shape

```md
### 🔗 Linked issue
<issue reference>

### 🧭 Context
<background and motivation>

### 📚 Description
<what changed and how>
```

## Section Guidance

### 🔗 Linked issue

- Reference the open issue this PR resolves: `resolves #123`, `fixes #456`, or `closes #789`.
- Put each issue on its own line; GitHub renders each as a card and auto-closes it on merge.
- Use `refs #123` for a related issue that should stay open.
- When no open issue exists, ask the user whether to create one first; if they decline, write a one-line reason instead of leaving the section empty.

### 🧭 Context

- Explain the background and why the change is needed: the problem, prior behavior, or requirement.
- Lead with the problem, not the solution. One to three sentences.

### 📚 Description

- Describe what changed and how. Lead with the PR's main story:
  - Feature: the outcome, intended users, and important boundaries.
  - Fix: the previous limitation, the observable failure, and the corrected behavior.
  - Refactor: the responsibility or maintainability goal, with structural changes separated from behavioral changes.
- Group material changes by responsibility instead of listing every file.
- Use exact names from the codebase for APIs, configuration keys, and error messages when they help review.
- Mention tests or checks only when evidence actually exists; otherwise state what has not been verified.

## Filled Example

```md
### 🔗 Linked issue
resolves #128

### 🧭 Context
Uploads larger than 100 MB failed with a generic `request failed` message, leaving users unable to tell whether the file was accepted.

### 📚 Description
Map the server's 413 response to a new `PayloadTooLarge` error in `upload/client` and surface it through the CLI with a hint about the size limit. Split the error mapping out of the retry path so network failures and size failures are no longer conflated.
```

## Submission Commands

Create the PR with the body passed through standard input. Use a quoted heredoc delimiter so Markdown stays literal:

```bash
gh pr create --base <base> --head <head> --title '<title>' --body-file - <<'PR_BODY'
<PR body>
PR_BODY
```

Update an existing PR:

```bash
gh pr edit <number> --title '<title>' --body-file - <<'PR_BODY'
<PR body>
PR_BODY
```

Verify afterwards with `gh pr view <number>` and return the PR URL.
