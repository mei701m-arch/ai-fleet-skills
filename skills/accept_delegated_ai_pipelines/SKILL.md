---
name: accept_delegated_ai_pipelines
description: Accept work built by another AI: map the pipeline, lock state-change authority, test every stage in the delegate runtime, and gate acceptance on first-hand evidence.
---

# Accept work built by another AI

## Map the pipeline before dispatch

- Write the pipeline as an ordered list of stages before you dispatch the build, naming the input, the output and the store each stage reads or writes.

- Name the stage that can fail silently for each link, such as a write that never lands, a page that shows a raw pool instead of the pipeline view, or a send step with no defined recipient.

- Give the specification to the other AI in a new task or new session, with the stage list and the acceptance checks in the same message.

## Lock state change authority

- State which statuses each actor may set, in writing, before any run starts.

- Reserve the final status for the actor who checks the authoritative system, and let collection or screening actors set only a pending status.

- Treat a writeback as a status risk, not a clerical step, and say in the dispatch that writing a screening conclusion back must not advance an item to final.

- Stop the pipeline and revert any item the delegate advanced beyond its authority, then restate the authority rule in the dispatch before the next run.

## Test every stage in the delegate runtime

- Run one small demo item through every stage in order before you accept any stage, and do not advance to building the next stage on a partial pass.

- Verify each write where it should land by reading the target store back, and count the rows that arrived against the rows the delegate claims it sent.

- Open the user facing page yourself and confirm it shows the pipeline view for the demo item, including its current stage and status, rather than the underlying raw pool.

- Check every path, script name and schedule the delegate relies on inside its own runtime, because a path that exists for you may not exist there.

- Test the interface as well as the data, including scrolling, column widths and whether text breaks mid word on the screen the user will open.

## Accept a delegated game on its main gameplay screen

- Never accept a game from the delegate pass report, a title or entry screen, a thumbnail or a cover image, because none of those shows the art and layout the player actually plays on.

- Open the game yourself, play the core loop as a first time player, and reach the main gameplay screen where the characters and objects appear before you record any verdict.

- View that main screen at full size, enlarging the screenshot when the objects are small, and check that the layout fills the intended portrait or landscape frame instead of rendering as a narrow strip or a letterboxed band.

- Inspect every character and object on the main screen for deformed shapes, extra or missing parts and wrong identity, so an object that should read as one thing is never passed while it visibly reads as another.

- Check the cover and icon separately at the size they will display, and never let a correct cover substitute for the gameplay check or a correct gameplay screen substitute for the cover.

- Record content depth separately from the visual verdict, naming the evidence behind any hours of play claim and labelling a structural estimate as unverified rather than presenting it as played time.

- Mark any title whose main gameplay screen you could not reach as unverified, never as passed, and name what blocked the check.

## Gate acceptance and present the result

- Record a pass or fail per stage or per title with the evidence you read yourself, and name anything you could not verify as unverified rather than passed.

- Refuse a conditional pass that rests on the first stage or the entry screen alone when later stages or the main gameplay screen are untested or broken.

- Flag stale source data in the demo output with its date visible, so an old record is never presented as a fresh result.

- Send nothing onward to a group, a customer or the user as final until the authoritative check has settled every pending item in the demo and in the first real run.

- Report the result by stage or by title, with the counts at each stage, the failures found and the fixes verified after retest, and make the pass, fail and unverified counts add up to the total checked.

- List the items still pending the authoritative check separately from the items that are final, and state plainly what remains unproven when a stage or screen could not be run.

## Alternatives for better results

- Shrink the demo to one or two items when a full run is slow, so the end to end check finishes the same day instead of waiting on volume.

- Freeze new building and run only the acceptance pass when stages keep being added faster than they are verified.

- Send the failing main screen screenshot with each game adjustment point, so the delegate fixes the exact deformed object or layout you saw instead of rechecking the entry screen.
