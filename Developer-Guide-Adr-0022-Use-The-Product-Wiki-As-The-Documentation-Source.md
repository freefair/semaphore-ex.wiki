<a id="adr-0022-use-the-product-wiki-as-the-documentation-source"></a>

## Status

Accepted. Extends ADR 0021's plain-Markdown contract.

## Context

The English manual must be available in the product's GitHub Wiki without a
second independently maintained documentation repository or a site build.
GitHub cannot render an ordinary repository directly as its Wiki; a Wiki has
its own Git repository.

This decision supersedes the reference-generation workflow in ADR 0011, ADR 0020 and ADR 0021.

## Decision

Move the English manual into `freefair/semaphore-ex.wiki.git`.
The product repository checks out this same repository as its `docs` submodule.
Edit Wiki pages in GitHub or in that checkout; these are two ways to edit one
source, not synchronized copies.
Keep page filenames globally unique and use Wiki page links without `.md`.
Store referenced images in the Wiki's `static` directory.
Maintain references directly as Markdown. Remove documentation generators and their pipeline dependencies.
GitHub supplies page titles; omit duplicate body titles.
Maintain a complete, hand-authored `_Sidebar.md` with short labels and collapsible topic groups.
The native alphabetical list of 254 pages is not a usable primary navigation: it hides subject relationships and truncates long names.
Group guides by reader task and keep developer internals, decisions and implementation plans under collapsed Development sections.
The product's Markdown checker validates the Wiki files without compiling them.

A mirror of the previous docs repository is explicitly rejected.
The prior docs repository is historical provenance, not an active dependency.
Translations are not migrated; this Wiki is English-only.
The old GitHub Pages publication is removed.

## Consequences

Publish Wiki changes before publishing a product commit that pins their revision.
Wiki edits made through GitHub do not automatically advance a product checkout's
submodule pointer; update that pointer deliberately when adopting the new docs.
Upstream product merges remain normal merges, while incoming upstream docs are
reviewed and adapted into this Wiki instead of merging a second docs fork.

The imported English source revision is `ef969a39dc1606545587ede012c3b0df336d5d9a`.
The Wiki preserves its initial Home commit and adds the migrated pages in a normal
commit; no published repository history is rewritten.
