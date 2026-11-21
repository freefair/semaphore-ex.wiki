<a id="adr-0066-upstream-dialog-frame"></a>

## Status

Accepted

## Context

Dialogs built for the fork used their own frame: no icon or close button in the title, filled primary buttons, untranslated text and errors in a snackbar behind the dialog. Next to the upstream dialogs they looked and behaved like a different product. [ADR 0062](ADR-0062-Fork-Owned-Frontend) makes the frontend fork-owned but keeps the upstream look as the reference.

## Decision

Every dialog of the fork uses the upstream dialog components: `EditDialog` for forms and information (title with optional icon, close and full-screen buttons, text buttons for cancel and save), `YesNoDialog` for plain confirmations. Dialog text is translated through the fork's locale dictionaries.
A form dialog whose content is not an upstream `ItemFormBase` form runs its action through the fork component `DialogForm`: it answers the dialog's save like an upstream form, validates the fields, shows a failure above the fields and keeps the dialog open. Errors of a dialog's action therefore appear in that dialog.
Buttons on the pages themselves are not part of this decision.

## Alternatives

Restyling the fork's own `v-dialog` markup to look like `EditDialog` would duplicate the upstream frame and drift from it with every upstream change.
Moving every fork form to `ItemFormBase` fits forms that edit one REST resource, but not dialogs that run an action such as a rotation, a test or a confirmed deletion.

## Consequences

New fork dialogs start from `EditDialog` or `YesNoDialog`. A long dialog scrolls as a whole, like upstream dialogs, and can be expanded to full screen where it offers that.
