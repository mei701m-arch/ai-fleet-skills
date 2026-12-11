---
name: serialize_shared_mac_control
description: Serialize control of a shared Mac one line at a time, classify tools by where they execute, and verify state before acting.
---

# Serialize shared Mac control

## Claim the channel before starting

- Check whether another work line, patrol or scheduled job is currently controlling the user's Mac before starting any Mac session, and name the line you found if one is running.

- Run only one Mac control line at a time, and let the running line finish or release the channel before the next line starts.

- Queue a timed task behind the running line instead of starting it in parallel, and record the wait so its later report can separate waiting time from work time.

- Stop at once when the user says they are working on the Mac, and wait for their explicit release before retrying a failed or busy channel.

## Check execution locality before parallel dispatch

- Classify a tool by where its work actually executes before sending it several tasks at once, because a cloud model does not mean cloud execution.

- Treat a local desktop IDE as executing on the user's Mac when it writes files, builds, previews or indexes there, even when its model runs in the cloud.

- Cap concurrent local-IDE tasks on the user's Mac at a small number (start with 2) and queue the rest; a burst of parallel local tasks can freeze the whole machine.

- Do not copy a send all prompts in sequence pipeline onto a local execution tool, and apply that pipeline only to platforms whose generation runs on the server, such as hosted generation platforms.

- Prefer a verified cloud running environment for local IDE work when one is available, and check the setting and its prerequisites first hand before claiming that route works on the user's edition.

- Fall back to local execution only after a first hand verified blocker on the cloud route, and report that specific blocker together with the concurrency cap you will use.

## Check the Mac is usable before a timed batch

- Check three separate states before a scheduled or timed Mac batch starts, namely the device online, the screen unlocked, and the control channel responsive.

- Treat an online device with a locked screen as not usable for the batch.

- Retest a channel that reports the Mac offline before reporting the device itself offline, because a failed control channel and an offline device are different states.

- Report a batch blocked by a locked screen or an unresponsive channel as not run, name which of the three states failed, and rerun it only after the user releases the Mac again.

- Never report a timed batch as sent or in progress from its schedule alone, and verify the first item landed before reporting any part of it as published.

## Verify the active window before acting

- Read back the active window, the active tab and the page title immediately before typing, clicking a publish or claim control, or submitting a form.

- Compare that readback against the page the current line intends to act on, and stop without typing when the page, system or editor does not match.

- Repeat the readback after any interruption, tab switch, patrol round or long pause during a long editor session, because the focus may have moved to another line's page while you were away.

- Verify the full editor content and cursor position before resuming typing after an interruption, so new text cannot land in the wrong field or in the middle of earlier text.

## Protect long and timed sessions

- Treat a long form or editor session as holding the channel for its whole duration, and do not let patrol or background lines switch its tabs while it is open.

- Finish or safely park a long session before a timed wave starts, or move the timed wave to its own later slot and report that choice before the wave time arrives.

- Give a timed task that cannot get the channel within its window a plain missed report naming the occupying line and the wait, rather than retrying until it times out or forcing control away from the other line.

- Close tabs the line no longer needs as it goes, and leave only the pages the next line needs open when the session ends.

## Verify before any irreversible step

- Read back the complete page content, the selected options and the attached component immediately before clicking publish, claim or submit on the Mac.

- Check the published or claimed result in the destination list right after the step, and name any difference between what was intended and what actually landed.

- Report a wrong page action, a mistyped field or a premature publish as soon as the readback shows it, naming which line caused the switch and what cleanup is still possible.

## Alternatives for better results

- Move work that does not need the Mac to a cloud session when the channel is busy, so only the steps that truly need the device wait for it.

- Split a long Mac session into a preparation stage done off the Mac and a short controlled stage on the Mac, so the channel is held for minutes rather than for the whole build.
