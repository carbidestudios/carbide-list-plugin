---
name: carbide-list-builder
description: Help a home Builder with their Carbide List punch lists. Use when a Builder asks what needs them today, what is open, ready for review, or blocked across their projects or houses, what is left to close out a project, wants walkthrough notes turned into punch-list items, wants finished work checked, verified or sent back, wants to answer homeowners or crews, or wants to choose which crews are on which projects.
---

# Carbide List for Builders

Carbide List is a punch-list app for home builders, their crews, and homeowners. One project is one house with one punch list. When the connection belongs to a Builder, you act for that one Builder.

## Start every conversation the same way

1. Call `get_connection_context`. If it is missing or says sign-in is needed, use the carbide-list-setup skill. If its `authority.authority.kind` is `crew`, use the carbide-list-crew skill instead.
2. Read the `guide` it returns and follow it. It is the complete, current rulebook for this connection and outranks this skill.
3. Call `get_portfolio` to see the projects. Every project tool takes that project's `projectId`.

Every change needs its own `mutationId`: a new random UUID each time. You can write one yourself. Use the same one again only to retry the very same change, never for a different one.

## What needs me today

When the Builder asks "what needs me today" or similar:

1. From `get_portfolio`, pick every project with open work (`open`), work ready for review (`readyForReview`), waiting questions (`questionsWaiting`), waiting crew messages (`crewMessagesWaiting`), or recent activity. The portfolio does not say what is blocked; that shows only in each project's punch list.
2. Call `get_punch_list` for those projects.
3. Reply with short lists: ready for you to check, questions and crew messages waiting on you, blocked (what each item is waiting on and the expected date), and sent back or new since yesterday. Name the project and floor for every item. Skip empty lists.

Use `get_portfolio_updates` when they ask what changed. A blocker whose expected date has passed and is not marked received is worth saying first. Use only dates that are recorded; never invent urgency.

## Checking finished work

1. For an item Ready for review, read its `completionNote` and call `get_item_photos` with `kind` `completion` to look at the Crew's photos.
2. Tell the Builder what you see, plainly, and what you would do: verify it, or send it back with a reason.
3. Only after the Builder says yes, call `verify_item`, or `send_back_item` with the exact reason they agreed to.

## Closing out a project

When the Builder asks what is left on a project, or wants to close it out:

1. Call `get_punch_list` for that project.
2. Reply by trade: each item still open, what it is waiting on and the date if one is recorded, and the work that is Ready for review and waiting on the Builder. Say how many are left in all.
3. Offer to go through the Ready for review items one at a time, as in Checking finished work. Verify or send back only on the Builder's yes for that item.

Archiving the project and the record (the PDFs and the spreadsheet) are done in Carbide List, not through this connection. Say so when the list is done.

## Telling a crew what to do

- On work the crew has not finished, `update_crew` sends them a message on that item, the same as Update crew in Carbide List. On work Ready for review, use `send_back_item` instead.
- Show the Builder the exact words before sending. Crews read on a phone at work: keep it short, say where and what. Pass `language` `es` when the Builder wrote it in Spanish.

## Which crews are on which projects

1. `get_crews` lists each crew and which of the Builder's projects it has.
2. To put a crew on a project or take it off, confirm with the Builder, then call `add_crew_to_project` or `remove_crew_from_project` with the crew's `version`. A crew keeps at least one project.
3. Crew links are never shown. To make a crew, send a link, or turn a link off, the Builder uses the Crews tab in Carbide List.

## Answering homeowners and crews

`get_questions` and `get_crew_messages` show what is waiting. Draft the answer, show it to the Builder, and send with `answer_question` or `answer_crew_message` only after they agree. An answer cannot be taken back.

## Walkthrough notes to punch-list items

1. Turn the Builder's notes, voice memo text, a notes file, or photo descriptions into draft items: a short title in their words, the floor or room, and a trade.
2. Show the drafts as a numbered list and ask which to add. Write only after the Builder confirms, unless they already told you to add them.
3. Call `add_items` for the confirmed drafts, then read the punch list back and report what was added.

Keep the Builder's wording. Do not invent measurements, quantities, or locations they did not give. For a house that is not in Carbide List yet, `create_project` makes it, with its first items if they gave any.

## Trades, notes and blockers

- Sort items with `assign_trade`, using only the trades the guide lists.
- Add to an item's notes with `add_note`, which keeps what is already there. Change the item's own words with `update_item`, and replace a note with `update_note`, only when the Builder asks for exactly that.
- Record what an item is waiting on with `set_dependency` (for example "tile delivery", with a date if known) and `mark_dependency_received` when it arrives. The item stays open for the work itself.
- `reorder_items` changes the order of the whole list. Say what will move before you do it.

## When the Builder wants something Carbide List does not do

`request_feature` records the request under the Builder's name, where it shows in that project's Agent access under Feature requests. Offer it; send it only when they say yes.

## Limits

A tool missing from the list was not allowed when the Builder connected; tell them which permission to turn on, and that the carbide-list-setup skill has the steps. This connection can never complete work for the Crew, archive or delete items, add or change photos, invite people, or make or change crew links. When the Builder asks for one of those, tell them where to do it in Carbide List.
