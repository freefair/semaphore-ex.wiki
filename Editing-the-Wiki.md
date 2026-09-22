<a id="maintain-the-wiki-documentation"></a>

## Edit a page

1. Open the page in the [Semaphore EX Wiki](https://github.com/freefair/semaphore-ex/wiki).
2. Select **Edit** and update the English content.
3. Use **Preview** to check headings, lists, tables and links.
4. Enter an edit message and select **Save Page**.

## Page names and links

Choose a short, descriptive page name, such as `Feature-Flags` or `OIDC-Keycloak`.
GitHub displays the page name as its title; start the body with introductory text or `##` sections.
Use `[Feature flags](Feature-Flags)` for a page link and append a heading anchor when linking to a section.
Keep existing anchors when changing headings that other pages link to.

## Navigation

Maintain `_Sidebar.md` as a Markdown link list with indented subtopics.
Add user guides and references to [Contents](Contents) and the relevant sidebar topic.
Architecture decision records and implementation plans remain outside both navigation lists.
Preserve the user's sidebar organization when updating link targets.

## Reference maintenance

Update parameter names, defaults, behavior and examples when their implementation changes.
Keep [Feature flags](Feature-Flags) aligned with reported flags, startup configuration and capability lifecycle controls.
Check links and preview the affected pages before saving.

## Git editing

For bulk edits, use a temporary checkout of `git@github.com:freefair/semaphore-ex.wiki.git` on `master`.
Fetch the current remote state before editing and publish with a normal fast-forward push.
Documentation publication is independent of the product repository.

## Keep feature descriptions consistent

Use the published product `develop` branch as the implementation baseline and record the exact reviewed commit in an audit or edit description.
Exclude uncommitted working-tree changes from current-feature claims.
Release-specific examples must identify their EX tag; a tagged release can predate a feature already present on `develop`.

For a changed feature, update its user guide, developer contract and any claims in [Product capabilities](Product-Capabilities), [Feature flags](Feature-Flags), [API reference](API-Endpoints) and [Contents](Contents).
Read the selected implementation through the root `go.work`; `pro/` compatibility stubs are not the shipped product.
Distinguish implemented runtime behavior from accepted compatibility fields, historical plans and upstream-only distribution instructions.

Validate internal page links and section anchors, JSON/YAML examples, and referenced API/configuration names before saving.
Use ordinary Markdown contents links rather than site-specific table-of-contents macros.
Keep historical slice criteria recognizable as engineering records, and preserve existing inbound anchors when renaming a section.
The sidebar is user-maintained; include new pages in Contents and relevant guides without reorganizing it unless explicitly requested.

## Product identity

Name the documented product **Semaphore EX**.
Describe its origin as a full-featured fork of Semaphore UI with further development when that context helps.
Installation instructions, tutorials, examples and support links use EX destinations or the reader's own infrastructure.
Do not present the upstream product, demo, chart, download or support forum as the EX destination.
Keep real technical identifiers, source-declared defaults and historical anchors exact; explain compatibility values rather than relabeling them as EX artifacts.
