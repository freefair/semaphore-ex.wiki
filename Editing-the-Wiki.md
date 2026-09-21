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
