# Carbide List for your AI agent

**Know where every punch-list item stands on every project, without driving out.**

Carbide List is the punch-list app built for home builders. Builders, crews and homeowners work from one list, and nothing counts as finished until the builder says so. This plugin connects your AI agent to your Carbide List account, so your punch lists answer back:

- **"What needs me today?"** One answer across every project: work ready for you to check, homeowner questions and crew messages waiting, and what is blocked, on what, and since when.
- **Walkthrough to list.** Paste or dictate your notes; your agent drafts the items by room and trade and adds the ones you approve.
- **Check work from where you are.** It reads the crew's note, looks at their photos, and tells you what it sees. You verify it or send it back with the reason.
- **Keep everyone moving.** Answer homeowners and crews, in English or Spanish, and put crews on the projects that need them.

It works in Claude Code, Codex, and Grok Build.

## Install

**Claude Code**

```
/plugin install carbide-list --marketplace carbidestudios/carbide-list-plugin
```

Then type `/mcp`, choose `carbide-list`, and **Authenticate**.

On a Claude Code older than 2.1.275, add the marketplace first: `/plugin marketplace add carbidestudios/carbide-list-plugin`, then `/plugin install carbide-list@carbide-list`.

**Codex**

```
codex plugin marketplace add carbidestudios/carbide-list-plugin
codex plugin add carbide-list@carbide-list
codex mcp login carbide-list
```

**Grok Build**

```
grok plugin install carbidestudios/carbide-list-plugin --trust
```

Then type `/mcps`, select `carbide-list`, and press `i` to sign in.

**Claude desktop, web or phone**

In Carbide List, open **Agent access → Connect your agent → Open in Claude**.

## Sign in

A browser opens on Carbide List.

1. Builders sign in to their Carbide List account. Foremen and crew leads paste the Crew link their Builder sent them under **On a crew?**
2. Choose what your agent may do. Reading is always on. Every other permission starts off.
3. Choose **Approve**.

Then ask: "What needs me today across my projects? Do not change anything."

## Who it is for

- **Builders** see what is open, ready for review, and blocked across every project, turn walkthrough notes into punch-list items, sort items by trade, record what an item is waiting on, look at a crew's photos, verify work or send it back, tell a crew what needs doing, answer homeowner questions and crew messages, and put crews on projects or take them off. Your agent shows you the words before it sends anything to a person.
- **Foremen and crew leads** see only the projects their Builder shared with that crew, in English or Spanish. Their agent can list the crew's work, track what an item is waiting on, suggest where to buy parts, add notes, message the Builder, and mark work ready for the Builder to review.

## What your agent can never do

It cannot complete work for a crew, delete anything, add or change photos, invite people, make or change crew links, or see a project you do not have access to. A crew's connection cannot verify or close work.

## Turning it off

Builders open **Agent access** in Carbide List and choose **Revoke**. A crew's connection shows on that crew under **Crews**, where the Builder can **Disconnect** it. Replacing a Crew link also turns off every connection made with it.

## What is in this plugin

- A connection to `https://app.carbidelist.com/mcp/portfolio`. You sign in on Carbide List; the plugin holds no password or key.
- Three skills: `carbide-list-setup` (connect, check, or fix the connection), `carbide-list-builder`, and `carbide-list-crew`.

## Support

https://carbidelist.com · [Privacy](https://carbidelist.com/privacy/) · [Terms](https://carbidelist.com/terms/)
