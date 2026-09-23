<a id="review-an-execution"></a>

Semaphore EX installations show an execution review inside the existing task and workflow start dialog.

## Tasks

1. Open a template's task dialog. The execution review loads automatically below the inputs.
2. Enter or adjust task inputs. The review refreshes automatically; **Run** stays disabled while the current review is loading or contains a denial.
3. Review the definition, input names and sources, resolved references, provisional runner selection, command shape, warnings, and denials, then choose **Run** once to start.

A failed preview displays an error and a **Retry** action. Closing and reopening the dialog loads a new review.

## Workflows

1. Enter workflow inputs and choose **Run**.
2. Review the execution plan.
3. Choose **Confirm run** to start the unchanged plan.

Secret values are never displayed. A lock icon only confirms that a sensitive input is present.

Runner selection is provisional until enqueue. If no runner is currently eligible, the review explains the stable rejection reasons and prevents confirmation.

If a template, workflow, resource, credential reference, runner state, capability, permission, or policy changes after the review, the start is stopped. The dialog then shows the updated plan; review it and confirm again. Task reviews refresh automatically before expiry while the dialog remains open. A normal heartbeat from an already-online runner does not invalidate the review; an actual availability change is still checked.
