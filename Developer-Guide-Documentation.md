<a id="maintain-the-wiki-documentation"></a>

## Quick start

The GitHub Wiki is the only maintained English documentation source.
The product's `docs` submodule is a checkout of this same Wiki Git repository.

From the product checkout:

```bash
GIT_SSH_COMMAND='ssh -o IdentitiesOnly=yes' git submodule update --init docs
node tools/check-docs.mjs
```

Read or edit Markdown directly; no documentation application or site build exists.

## Edit and publish

1. Confirm the Wiki remote is `git@github.com:freefair/semaphore-ex.wiki.git` and inspect `git -C docs status` before switching revisions.
2. Fetch the Wiki's `master` branch with `GIT_SSH_COMMAND='ssh -o IdentitiesOnly=yes' git -C docs fetch origin master`.
3. On a clean checkout, use `git -C docs switch master` and `git -C docs merge --ff-only origin/master`; on a fresh detached clone use `git -C docs switch -c master --track origin/master` if the local branch is absent.
4. Edit a page, or edit it through GitHub's Wiki editor and fetch that commit locally.
5. Run `node tools/check-docs.mjs` from the product repository. Update the relevant Markdown reference when a configuration, CLI or API contract changes.
6. Commit changes in the Wiki checkout and publish with `GIT_SSH_COMMAND='ssh -o IdentitiesOnly=yes' git -C docs push origin HEAD:master`.
7. Stage and commit the product's updated `docs` pointer, then publish the product branch.

Use a repository-local author identity and normal fast-forward pushes.
Keep uncommitted edits when adopting a newer Wiki revision; resolve conflicts rather than resetting them.

## Page names and links

Use unique root-level Markdown filenames such as `Admin-Guide-Configuration.md`.
Link to `[Configuration](Admin-Guide-Configuration)` inside the Wiki.
GitHub renders the page title from its filename. Start the body with introductory text and use `##` for sections; omit a duplicate `#` title. Preserve a stable custom anchor with a separate HTML anchor if needed.
Maintain `_Sidebar.md` directly as Markdown, using short link labels and nested `<details>` sections grouped by reader task. Add each page to its relevant sidebar group and to [Contents](Contents). Keep implementation plans and architecture records collapsed under Development. The native alphabetical Pages list is a supplementary search index.
Store images under `static/` and link using the Wiki's raw GitHub asset URL.

## Reference pages

Edit configuration, CLI, API endpoint and API model references directly as Markdown.
Update defaults, field descriptions, examples and links alongside contract changes.
`task docs:check` only reads files to check links, anchors and Markdown formatting.
There is no reference generation, compilation or frontend build in the documentation workflow.

## Prior hosting

The separate documentation fork is no longer checked out or synchronized.
Its GitHub Pages publication at the former project-site path is disabled.
No scheduled mirroring workflow or publishing credential is required.
