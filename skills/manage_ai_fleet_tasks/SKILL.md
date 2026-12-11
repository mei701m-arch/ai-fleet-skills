---
name: manage_ai_fleet_tasks
description: Inventory, deduplicate and clean up scheduled tasks across every AI you run, verify the result by name, and leave a formal task list.
---

# Manage the user AI fleet and its scheduled tasks

## Inventory every AI before changing anything

- List every AI the user runs before proposing changes, including AIs nested inside another AI and ones that are not currently open. An inventory that misses one AI is incomplete, however tidy it looks.

- Count scheduled tasks per AI and record each task name, schedule, enabled state and what it produces. Start with inventory only and delete nothing in this pass.

- Flag the three waste shapes explicitly. Near duplicate variants of one task, disabled one off tasks that keep rerunning in records, and the same job run by two AIs or by a local and a cloud copy.

- Flag overlaps across AIs as open questions for the user when two dashboards or reports may cover the same audience or data, rather than assuming they are duplicates.

## Get a decision per group before executing

- Present the cleanup grouped by AI, with the duplicates, the dead tasks and the protected tasks named separately, and let the user decide each group.

- Record any family of tasks the user says must not be touched, by name, and treat that list as a hard boundary for every later step.

- Keep the cleanup discussion in the channel the user chose for it. Do not move it to email or another channel on your own.

## Execute in new sessions and verify by name

- Give each cleanup instruction in a new task or new session in that AI, never by continuing an old task there.

- Write the instruction as a complete numbered list of exactly which tasks to delete, which to disable and which to keep. A partial instruction is the known cause of an AI reporting zero deletions and losing the requirements.

- Verify the result yourself by name and count after execution. Confirm the deleted and disabled counts, confirm the protected family is intact, and report any friendly fire immediately.

- Distrust a self report of completion from the AI that did the cleanup. Re issue the full numbered instruction in a fresh session when the reported counts are zero or do not match the inventory.

## Leave a formal list

- Close the cleanup with a formal list of what remains per AI, with each surviving task name, its schedule and its enabled state, so later overlap checks start from the list instead of a new inventory.

- Note overlaps you left unresolved, such as two AIs producing similar briefs at nearby times, and carry them as open items rather than silently keeping both.

## Alternatives for better results

- Disable a doubtful task for one cycle instead of deleting it when the user is unsure it is dead, so a wrong call costs one run rather than the task.

- Stagger two overlapping reports the user wants to keep so their outputs can be compared on different days instead of competing in the same slot.
