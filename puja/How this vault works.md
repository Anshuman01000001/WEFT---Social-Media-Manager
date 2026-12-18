---
type: guide
status: active
tags:
  - guide
aliases:
  - Vault guide
---
# How this vault works

Back to [[00 Home]]

## The three ways to organise in Obsidian (and what each one is for)

| Tool | What it does | How this vault uses it |
|---|---|---|
| **Links** `[[Note name]]` | Connect ideas. **Links are what draw the lines in the graph.** | The main organising tool. Every note links to related notes. |
| **Tags** (in properties) | Group notes by *kind*. | One tag per note to say what kind of note it is: `component`, `concept`, `job`, `integration`, `decision`, `project`, `moc`, `guide`. They also colour the graph. |
| **Folders** | Where the file sits on disk. | Kept shallow and only for tidiness. Obsidian doesn't need folders to find things, because links work across folders. |

Rule of thumb: **link for meaning, tag for kind, folder for tidiness.**

## Properties (the block at the top of each note)
Each note starts with a properties block between `---` lines:

```yaml
---
type: component      # same as the tag, readable at a glance
status: planned      # planned / active / done / dropped
tags:
  - component        # no # sign inside properties
aliases:
  - Gmail   # other names for this note
---
```

- **Aliases** let you write `[[Gmail]]` and still land on the note called [[Gmail SMTP]].
- Edit properties in Reading view by clicking on them, or switch to Source mode to see the raw text.

## Linking habits that make a good graph
1. **Link every new note to a hub.** That's [[00 Home]] or one of the notes it lists. A note with no links shows up as a lonely dot (an "orphan").
2. **Link inside sentences, not just in lists.** "The [[Scheduler tick]] reads from the [[Data model]]" records *why* two notes are connected.
3. **One idea per note.** If a note covers two topics, split it and link the halves.
4. **Note names must be unique**, because links use the name rather than the folder. Use clear, specific names.
5. **Don't use `: / \ # ^ [ ] |` in note names.** Obsidian either blocks these or they break links. That's why decisions are named `Decision - ...` and not `Decision: ...`.
6. **Faded nodes in the graph** are links to notes that don't exist yet. That's fine: treat them as a to-do list. Click one to create the note.
7. **Link to the decision that made it so, not just the component.** A note that exists *because* of a decision should link that decision.

### Useful link forms
- `[[Main process]]`: a normal link
- `[[Main process|the background process]]`: the link shows as "the background process"
- `[[Data model#Tables]]`: jumps straight to a heading
- `![[Architecture overview#Diagram]]`: embeds that section inside another note

## Graph view
> **Open the `puja/` folder as the vault, not the repository root.** The graph colours and the templates folder are configured in `puja/.obsidian/`, and there is a second, incomplete `.obsidian/` in the repository root that will shadow them if you open the wrong one.

- **Global graph**: `Ctrl/Cmd + G`. Colours come from the groups in graph settings (already set in this vault):
  - `tag:#component`, `tag:#job`, `tag:#integration`, `tag:#concept`, `tag:#decision`, `tag:#project`, `tag:#moc`
  - To change them: open the graph → gear icon → **Groups**.
- **Local graph**: right-click a note's tab → *Open local graph*. It shows only that note's neighbours, which is often more useful than the full graph.
- Keep *Tags* switched off in graph filters. Otherwise every tag becomes its own node and clutters the picture. The colours already show the tags.

## Adding a new note (the routine)
1. Create it in the right folder (or anywhere: folders are only for tidiness).
2. Insert a template: the **Templates** core plugin is on and the template folder is already set to `_templates`. Run the command palette (`Ctrl/Cmd + P`) → *Templates: Insert template*.
3. Fill in the properties (`type`, `status`, `tag`).
4. Add a "Back to" link to its hub, plus at least one link inside the text.
5. Add it to the matching section of [[00 Home]].

## Folder map
- `01 Project`: brief, scope, open questions, risks
- `02 Architecture`: the building blocks
- `03 Concepts`: ideas that run across several components
- `04 Integrations`: outside APIs
- `05 Jobs`: things that run on a schedule
- `06 Decisions`: why we chose what we chose (one note per decision)
- `_templates`: blank starting notes; their tag is `template`, so you can filter them out of the graph with `-path:_templates`
