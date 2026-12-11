---
name: hand_over_team_websites
description: Hand over a website only after checking access from the recipient side, running a review gate, and piloting with real recipients.
---

# Hand Over Team Websites

## Name the recipients and their access context

- Identify who must actually open the site before judging any link, such as your team, named customers or individual stores.

- Write down the context those recipients will open it from, including whether they are inside your organisation's network, outside it, logged in or on a phone.

- Classify each link before testing, as public, organisation network only, login or session bound, a temporary tunnel or a single file with no hosting.

## Check access from the recipient side

- Open the returned URL with a fresh browser session outside the builder session that created it and record whether it loads without that session.

- Treat a dead temporary tunnel, a login wall the recipients do not have and a file that exists only inside another AI session as not delivered.

- Change the delivery mode when the intended recipients cannot open the link, for example by having someone inside the access boundary generate the output inside the access boundary and send a document pack or summary image instead.

- State the access limit plainly in the handover instead of presenting the link as live and letting recipients discover it.

## Run the handover gate in order

- Check the site yourself first for the main flow, the correctness of the data it shows and whether a first time user can understand it in one pass.

- Send a site that passes your check to an independent test team for testing before any wider handover, and collect their failures by page and flow.

- Send a tested site through a product and operations review after testing, so complexity, missing steps and unusable wording are fixed before rollout.

- Record the verdict per site as passed, conditional for internal use only or sent back, and never convert a conditional verdict into a full rollout.

## Pilot before wider rollout

- Pilot a passed site with three to five real recipients from the intended group and confirm each one could open it and complete the main flow.

- Fix every open failure and blocking confusion found in the pilot and retest with the affected recipients before expanding.

- Report the handover with the link type, who could open it, the gate verdict, the pilot result and the fallback delivery mode where one was needed.

## Alternatives for better results

- Deliver a document pack generated inside the access boundary when no hosting route the recipients can open exists, rather than delaying the work while chasing a public link.

- Shrink the pilot to two recipients when time is short, as long as at least one of them opens the site from outside the builder and organisation context.
