# Maintain the Wiki documentation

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
5. Run `node tools/check-docs.mjs` from the product repository. If configuration, CLI or API contracts changed, run `task docs:gen` and include the generated reference pages.
6. Commit changes in the Wiki checkout and publish with `GIT_SSH_COMMAND='ssh -o IdentitiesOnly=yes' git -C docs push origin HEAD:master`.
7. Stage and commit the product's updated `docs` pointer, then publish the product branch.

Use a repository-local author identity and normal fast-forward pushes.
Keep uncommitted edits when adopting a newer Wiki revision; resolve conflicts rather than resetting them.

## Page names and links

Use unique root-level Markdown filenames such as `Admin-Guide-Configuration.md`.
Link to `[Configuration](Admin-Guide-Configuration)` inside the Wiki.
Use normal Markdown headings; preserve a stable custom anchor with a separate HTML anchor if needed.
Add each new page to [Contents](Contents) and choose a short entry in `_Sidebar.md` only when useful.
Store images under `static/` and link using the Wiki's raw GitHub asset URL.

## Reference pages

`task docs:gen` writes configuration, CLI, API endpoints and API models directly into this Wiki checkout.
Their output is committed Markdown; readers never run a generator.
`task docs:check` checks both Markdown links and reference freshness.
Update configuration descriptions in the product source or its reviewed description metadata.

## Prior hosting

The separate documentation fork is no longer checked out or synchronized.
Its GitHub Pages publication at the former project-site path is disabled.
No scheduled mirroring workflow or publishing credential is required.
