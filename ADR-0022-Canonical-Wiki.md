<a id="adr-0022-use-the-product-wiki-as-the-documentation-source"></a>

## Status

Accepted. Supersedes the documentation publication workflow in ADR 0011, ADR 0020 and ADR 0021.

## Context

Documentation belongs in the product Wiki and must be editable independently of the application build.
A product submodule adds an unwanted local checkout and a commit pointer to maintain.

## Decision

Maintain English documentation in `freefair/semaphore-ex.wiki.git`.
Edit pages directly in GitHub or use a temporary Git checkout for bulk edits.
Keep documentation publication independent of the application repository, with no docs submodule or docs CI job.
Maintain references by hand and use GitHub's Markdown rendering.
Use short page names, omit duplicate body titles, and maintain a plain nested Markdown sidebar.
Keep architecture decision records and implementation plans out of the sidebar and Contents.
Retire the separate docs repository and its Pages publication.

## Consequences

Wiki edits require no product commit or build.
Update affected pages when product contracts change.
Keep published Git history intact; the imported documentation source revision is `ef969a39dc1606545587ede012c3b0df336d5d9a`.
