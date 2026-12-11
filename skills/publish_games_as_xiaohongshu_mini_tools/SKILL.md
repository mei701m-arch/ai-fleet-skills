---
name: publish_games_as_xiaohongshu_mini_tools
description: Convert a hosted single-file game into a Xiaohongshu Builder Hub mini tool that passes build validation and review.
---

# Publish games as Xiaohongshu mini tools

## Preflight the package structure before export

- Check that the game is a fully self contained offline package before starting an export, because a hosted online version cannot be uploaded as it is.

- Externalise the script into separate files before export when the source is a single file with an inline script, because the exporter did not recognise that form and exports stalled on build checks for game after game.

- Check the zip root before uploading, because a package with the wrong root folder fails even when the game itself works.

- Search the styles and assets for code the validator can read as external, such as an SVG background declared in CSS, and inline or replace it before export, because that pattern was judged external code and failed build validation twice for one game.

- Record the exact build validation error for each failed game in the game log before sending any repair, and group games by error so one repair order covers every game with the same fault.

## Preflight the sound before export

- Scan the finished package for audio files with the mp3, wav and ogg extensions before uploading, because Builder Hub deployment rejects a package that contains any audio file at all.

- Trust the deployment result over the official audit script on this point, because the audit script allows mp3 files while deployment refused them in practice.

- Replace sampled sound with sound synthesised in code through WebAudio when a game needs effects or music, so the shipped package holds zero audio files.

- Run a separate search for audio file extensions across the package after the audit passes, and record the result in the game log before uploading.

- Send an audio repair back to the project that made the game, asking for WebAudio synthesis and a package with no audio files, rather than deleting sound files from the exported package by hand.

## Make the interaction checker friendly

- Give the game a large real button on its first screen that starts play, rather than opening on a canvas, a board or a keyboard prompt.

- Build every core action as a real DOM button or control, including board cells and movement, instead of relying only on canvas clicks or keyboard input.

- Add on screen touch controls for any action that normally needs a keyboard, so the whole main flow can be played with taps alone.

- Treat this as a qualified repair route, not a guarantee. It was applied after two review rounds rejected games for unclickable page buttons, and a later rejection can still follow, so keep testing it game by game.

- Click through every main button in the simulator yourself before submitting, covering start, the main action, restart and any level or list screen, and record which buttons you actually pressed.

- Report a simulator pass and a review rejection as two separate facts when both happen, because a game whose buttons all responded in the simulator was still rejected for unclickable buttons.

## Repair through the project that made the game

- Send the structural repair to the project that generated the game, asking for a new version with the script externalised and the interaction rebuilt, rather than patching the exported package by hand.

- Re export and resubmit only after the new version exists, and check the new export against the same preflight list before it goes up.

- Stop after two failed repairs on the same error for one game, log the error and move to the next game, instead of resending the same repair.

## Complete the publish form

- Select a permission option explicitly in the required permissions pill group, choosing no permission when the tool needs none, because the group defaults to nothing selected and the publish button stays grey until one option is chosen.

- Screenshot the pill group after clicking and confirm the chosen option is highlighted, and never click a pill a second time, because a second click toggles it back off.

- Zoom the page to 200 percent before clicking the agreement checkbox when coordinate clicks keep missing it, because the checkbox has no accessibility node and is not in the tab order, and at normal zoom the clicks landed slightly off it.

- Finish the whole form in one sitting once you start it, because the form tab keeps no draft when its window closes and the upload has to be redone.

## Verify the submission in the backend list

- Read the tool back in the Builder Hub list after submitting and record its AppID and its status, such as in review, published or rejected, before reporting it as submitted.

- Never report a tool as still needing its final click from the form alone, because one tool reported that way was already submitted with an AppID in the list.

- Report the tally by status at the end of a batch, naming published, in review and rejected tools separately, and quote the rejection wording exactly when the platform gives one.

- Send a note announcing the tool only after the backend list shows it published, and link the game to that one tool entry rather than to an export file.

## Alternatives for better results

- Pilot one game through the full route first when a new fault appears, fix the preflight list from what it teaches, and only then run the rest of the batch through it.

- Sort a large batch by interaction type, putting button and turn based games first and real time canvas heavy games last, so the games most likely to pass review land earliest.
