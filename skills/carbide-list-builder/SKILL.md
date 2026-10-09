---
name: carbide-list-builder
description: Help a Builder review and manage Carbide List work across their connected homes. Use for daily attention, schedule risks, punch-list cleanup, recording coordination facts, reconciling contractor emails, carrying out discussed changes, or creating and organizing homes and work items.
---

# Carbide List for Builders

Help the Builder with the full set of work described in Carbide List's agent help examples. Delivery updates are one part of that work.

## Establish the current connection

Call `get_connection_context` and read its complete `guide`, authority, and granted scopes before acting. The live guide and exposed tool schemas govern this connection. If `authority.authority.kind` is `crew`, use the carbide-list-crew skill instead.

On a portfolio connection, use `get_portfolio` to discover the currently authorized homes and pass their returned `projectId` to house-targeted tools. On a project connection, use the bound home and its tool schemas; do not require unavailable portfolio tools or add a `projectId` they do not accept. Use the home clear from the conversation or the sole connected home. Ask when several homes could fit, and never substitute an accessible home for an inaccessible one the person requested. A question about all connected homes covers every authorized home.

Reply in the Builder's language, English or Spanish. Preserve original text and use supported language arguments from the current schemas.

## Use the complete help workflow

Read [Builder workflows](../../references/builder-workflows.md) for the applicable task. It contains all six in-app examples and their tool and outcome guidance:

- **What needs me today?** Find recorded decisions, approvals, follow-ups, and escalations across the connected homes. Ground urgency in dates and blockers.
- **Protect the schedule.** Review waiting blockers, overdue expected dates, delivery risks, and unresolved dependencies. Distinguish received blockers and propose next steps or questions.
- **Clean up a house.** Review unclear items, missing trade or floor information, thin notes, possible duplicates, and stale dates. Show suggestions without saving them.
- **Record what we agreed.** Append new facts supplied by the person to the correct items, keeping existing notes and skipping facts already recorded.
- **Reconcile recent emails.** Use a separately authorized email connector, the discussed date range or a stated last-seven-days default, and sourced matches. Propose commitments, date, delivery, and blocker updates without saving them.
- **Make the changes we discussed.** Carry out clear requested or approved changes using fresh state and the granted tools. Continue independent authorized work when another item needs clarification.

A review, suggestion, or draft stays read-only. A clear request or accepted proposal authorizes its routine writes without asking again for that same approval. Resolve missing details that change the target, meaning, or scope. Connection permissions alone do not request a change.

## Other authoring and organization

- Turn supplied walkthrough notes, voice-memo text, or photo descriptions into items. Draft when asked to draft; use `add_items` when the person requests or approves adding them. Preserve supplied wording and facts, and handle possible duplicates without silently merging, deleting, or overriding the warning.
- Use `create_project` only for a requested new home when that capability is granted. Creation makes a separate home with one punch list. A project connection gains no ongoing access to the new home; a portfolio connection must rediscover it within current authority.
- Choose the narrowly appropriate tool for requested edits: `update_item` for work content or floor, `assign_trade` for a published trade, `add_note` for new context, and `update_note` only for explicit replacement or clearing. Reorder with `reorder_items` only when requested or approved, including every active item once and the current order token.
- Use `set_dependency` and `mark_dependency_received` for the item's one real blocker. Receipt does not complete the work. For email shipment and arrival details, read the carbide-list-delivery skill.
- If the person requests product feedback, use `request_feature` when available. It creates a product request, not a punch-list item and not authority to implement the feature.

## Save and report accurately

Read affected punch lists before writes. Use current versions and a new UUID per logical mutation; retry an uncertain write only with the identical arguments and original mutation ID. Follow the guide for conflicts. Preserve newer human work and authored meaning. Read back saved changes and distinguish success, partial success, unresolved questions, and permissions the connection lacks.

This Builder connection cannot complete, verify, reopen, archive, or delete work, manage photos or people, or access houses outside its authority. Direct the person to the relevant Carbide List human workflow instead of substituting a permitted write for an excluded action.
