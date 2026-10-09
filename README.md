# Carbide List plugin

Connect an AI assistant to your residential punch lists. Review what needs your attention, protect the schedule, clean up a house, record agreed details, reconcile recent emails, and carry out the changes you request. Builders can also create and organize homes and work items within their permissions. Crews retain their existing Crew view access, in English or Spanish.

## Package and development status

This folder is the source of truth for https://github.com/carbidestudios/carbide-list-plugin. Its name remains `claude-plugin/carbide-list` for compatibility. Root `plugin.json` and `mcp.json` provide the portable Agent Plugins package for Codex/OpenAI hosts; `.claude-plugin/plugin.json` and `.mcp.json` retain the Claude package. All hosts share the skills and the existing OAuth-protected portfolio MCP endpoint.

This is a development package. Native Codex and Claude routes already exist in the application. ChatGPT's stable callback requires the accompanying server change (RFC 9207 issuer identification and one exact hosted callback); it must be released through the application's normal gates before live ChatGPT connection can be accepted. No public directory submission or live ChatGPT acceptance is implied by this package.

## Connect and try it

- **Builders:** sign in to your Carbide List account and approve the permissions you want the assistant to use.
- **Crews:** connect with the Crew view link your Builder supplied. You see only the houses and items shared with that crew.
- **Codex development:** use the application repo marketplace at `.agents/plugins/marketplace.json` to discover this local package and install it through the plugin directory. Installation and account connection are separate.
- **ChatGPT development after the server release:** enable developer mode, add `https://app.carbidelist.com/mcp/portfolio`, and choose the existing DCR/public-client OAuth flow. Check the management page's exact redirect URI against the allowlist. Use the portable package's skills with that registered connection; a local `.app.json` mapping must contain the real registered `plugin_asdk_app...` ID, never a placeholder.

Try any of the six examples below. Email text must be provided by the person or retrieved through a separately authorized email service. The plugin does not monitor an inbox.

## All six agent help examples

The plugin includes every example from Carbide List's **Try asking your agent** help:

| Example | What the assistant helps you do |
| --- | --- |
| What needs me today? | Find decisions, approvals, follow-ups, and escalations across connected homes, using recorded facts. |
| Protect the schedule | Review waiting blockers, overdue expected dates, delivery risks, and missing information. |
| Clean up a house | Suggest clearer items, organization, and notes; flag possible duplicates and stale dates without saving edits. |
| Record what we agreed | Append new coordination facts you supplied, preserving existing notes and skipping already-recorded details. |
| Reconcile recent emails | Review relevant contractor and supplier messages over the discussed range or a stated seven-day default; cite sources and propose updates. |
| Make the changes we discussed | Save the changes you requested or approved using fresh state, and report saved and unresolved work. |

Read [Builder workflows](./references/builder-workflows.md) for the complete prompts and behavior. Reviews and drafts stay read-only; clear requested or approved changes proceed within the connected permissions. Delivery handling is part of this broader set of workflows.

## Delivery behavior

Each item has one waiting-on blocker with an optional expected date. Shipping details stay in an appended source note; the expected date represents arrival/resolution. Matching requires the correct house and item, ambiguous matches require clarification, and email content is not write authorization. New email-derived dates follow the live guide's request/confirmation rule. Receipt does not complete or verify work.

## Limits and release acceptance

The assistant cannot verify or close work, delete items, manage photos or access links, invite people, or see houses outside its connection. Builders retain completion and verification; crews may report ready for review only through their separate permissions and confirmation workflow.

Before calling the ChatGPT plugin live: deploy the reviewed server candidate with version-specific owner authorization; install and connect through the real client; test the scenarios in [acceptance scenarios](./references/acceptance-scenarios.md); verify revocation; and complete public-directory requirements if publication is requested. Public submission additionally needs publisher verification, dedicated reviewer sample data, five positive and three negative validation cases, and a demo video. Enterprise workspace-domain restrictions require verified-email UserInfo/OIDC; the Claude migration checklist also requests UserInfo for OAuth plugins, so its applicability remains a submission gate to confirm. This candidate does not expand identity scopes. No public submission is part of local package development.

Support, privacy, and terms: https://carbidelist.com/#faq, https://carbidelist.com/privacy/, https://carbidelist.com/terms/.
