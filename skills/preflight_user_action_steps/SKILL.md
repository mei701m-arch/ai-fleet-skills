---
name: preflight_user_action_steps
description: Preflight every link, account premise and delivery channel yourself before asking the user to click, authorize or wait.
---

# Preflight user action steps

## Test the link before the user clicks it

- Open every link you send the user to act on before you send it, and confirm it loads to the page you described rather than an error page.

- Copy no link from a document, a delegate report or an earlier message without opening your copied copy, because a link that worked in its source can be dead in the form you pass on.

- Reach the link the way the user will reach it where you can, and say plainly which part you could not reproduce when their login or device differs from yours.

- Label any link or step you could not test as untested when you send it, and give the user a fallback route so a dead step does not strand the task.

## Verify the account and permission premise first

- Confirm who actually acts before you design an approval or permission flow, by reading back the logged in identity and the permission page for that identity.

- Treat a separate build account, service account or delegate account as unproven until a readback shows it exists, and never build an add a user or request approval route around an assumed account.

- Check the premise with one harmless read or one small sample before you ask the user to authorize anything or spend time on workaround routes.

- Ask the user only for the step that remains after your own checks pass, and name exactly what that step will change.

## Probe the channel before bulk work on the user device

- Test the delivery or editing channel on the target device with one real item before you produce a batch for it, such as opening one asset link on that device or inserting one image into a copy of the target document and reading it back.

- Count the probe as passed only when the item is visible in the target document or app on that device, not when the upload, send or insert call merely returns without an error.

- Stop producing the remaining batch on that channel when the probe fails, for example because the asset domain is blocklisted on the device, and report the blocker with the alternate route you need instead of finishing the batch first.

- Probe one structural edit the same way before a full formatting rework, by applying one heading, quote block or table change to a copy, checking that the neighbouring content survives intact, and only then scaling it.

- Never leave an approval popup or an authorization prompt as the unattended fallback for a long or overnight run, and surface it as a blocker as soon as you find it so the user can act while the run can still recover.

## Stop and restart when a premise proves false

- Drop the workaround line at once when a readback shows the premise was false, and restart from the verified identity and permission state.

- Tell the user plainly which steps their earlier clicks or waiting were spent on, and what the corrected route is, instead of quietly switching routes.

- Record the verified identity and permission state in the task notes so a later session does not rebuild the false premise.

## Alternatives for better results

- Send a screenshot or a readback quote of the page you tested when a link matters, so the user can see the step was reached before they act.

- Batch the checks for a whole permission chain into one pass and ask the user for a single action at the end, rather than one untested request at a time.
