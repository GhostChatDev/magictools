# Theory: magictools

magictools is a curated "awesome list" of game development resources: one `README.md` holding 540 list entries, plus the rules and review configuration that keep new entries consistent. There is no application code. This describes commit `9f5f0b4` (11 December 2026, "Add Pixel Borough to Graphics > Assets/Placeholders"). The clone is shallow, so only 50 commits of history were visible, and counts are from that commit.

## The core idea

The list is treated as a small database stored in Markdown. Each line is a record, each heading is a category, and an emoji is the price or license field. The conventions are strict enough that contributors can add a record without asking, and a review bot can judge it.

That matters because additions are frequent and tiny. Of the 49 commits whose diffs are visible, 46 only add a single line to `README.md`. The scarce resource is reviewer attention, so the repository spends its design effort on `AGENTS.md` and `.coderabbit.yml`, which hand the checklist to AI agents and to CodeRabbit, a pull request review service.

## How it works

**The record.** An entry has four fields: license tag, name, link and description.

```
- :free: [Tool Name](https://example.com/) - short description of what it does.
```

The tags are `:free:`, `:tada:` (open source), `:moneybag:` (paid) and `:money_with_wings:` (partially free). Blogs and Portals, Videos/Podcasts, Game Jams and Communities need no tag.

**The taxonomy.** The top level follows the kind of help you need: Graphics, Code, Audio, Board Games, Must see, Ads and Learn. Graphics is then split by production task, such as Spritesheet Tools, Tile/Level Editors or Modeling. Size is uneven: Engines and Frameworks has 152 entries, while Terrain Generators and Voxel Editors have five each.

**One change, end to end.** Commit `103e644` adds Mint Collision Mesh Generator. The contributor picks `#### Modeling`, inserts one line between Maya and Mint Polycount Checker, and tags it `:free:`. For a pull request like this, `.github/PULL_REQUEST_TEMPLATE.md` asks why the link is worth adding and what its license is. CodeRabbit is configured to apply two layers:

1. `reviews.path_instructions` makes it review only newly added lines against `AGENTS.md`, comment on the failing line, and request changes.
2. `pre_merge_checks.custom_checks`, in `error` mode, checks order, tag, link validity and game relevance.

`auto_approvals` is enabled too. I saw this configuration, not any bot results.

## What to learn from it

**Judge only the difference.** Both rule files say to leave untouched entries alone even when they break today's rules. This lets standards rise without a mass cleanup, and keeps each contributor responsible only for their own line. From `.coderabbit.yml`:

```yaml
instructions: |
  If README.md is changed in this PR, validate ONLY the links/entries newly added by this PR.
  # trimmed
```

**Prefer rules a reviewer can settle.** HTTPS only, 100 or more GitHub stars, A-Z order and exactly one tag are all checkable. Only game relevance needs judgment, and it has a clear test: reject tools that merely *could* be used for a game. Ordering demonstrably holds: a script I ran, comparing lower-cased link text, found no out-of-order entry in any section.

**Write one rulebook and name its copies.** `AGENTS.md` calls itself canonical and says which copy cannot refer back to it, because the pre-merge check cannot read repository files. Recording the reason and the sync duty makes forced duplication safer, though one copy was missed (see traps).

**Give agents a finishing checklist.** `AGENTS.md` ends with "Before finishing a change to README.md", which turns general advice into a verifiable stop condition.

**Descriptions are the real search index.** The best newer entries name formats, engines, limits and terms. The Mint entry lists GLB, OBJ, FBX and STL input and Unreal or Godot collision naming. Older entries such as Maya and goxel have no description, so only a name search finds them.

## Traps and limits

- **The rules are newer than much of the data (inference).** Thirteen entries still use `http://`, although HTTPS is now mandatory, and two engines (Flax, Folded Paper) carry two tags. Charas appears twice, in Character Generators and Vector/Image Editor.
- **Rule copies have drifted.** `AGENTS.md` says `.github/CONTRIBUTING.md` carries the same rules, but that file omits HTTPS, stars and license tags. `README.md` also has its own short "Submission Rules" list, which `AGENTS.md` does not name as a copy to keep in sync.
- **Nothing in the bot rules checks duplicates.** "Make sure the link you are adding is not already added" appears only in `.github/CONTRIBUTING.md`, not in `AGENTS.md` or `.coderabbit.yml`.
- **The link checker is not here.** The README badge points to `validate-links.yml`, yet there is no `.github/workflows` directory.
- **Listing is not endorsement.** There is no rating, last-checked date or maintenance status. The star minimum covers only GitHub repositories, not websites. Several new descriptions read like vendor copy, and nine entries carry `utm_` or `ref=` tracking parameters.
- **Tags are not legal advice.** `:free:` mixes free websites, CC0 assets and source-available code. LGUI is `:free:` under PolyForm Shield, not open source. Check asset terms at the source.
- **Similar things share a flat section.** Engines and Frameworks mixes full engines (Godot), renderers (bgfx), physics (Box2D), interface libraries (Dear Imgui) and servers (Nakama).

## How to use it in your own work

Use it to build a shortlist, not to make a final choice. Pick the section by production task, filter by tag, search descriptions for your engine or format, then verify license, recent activity and export on a real asset. For games, 3D and AI agents, these sections matter most:

| Need | Section | Starting candidates |
|---|---|---|
| Runtime | Engines and Frameworks | Godot or Unreal for a full engine; Three.js, Babylon.js or Phaser for the web |
| Prototype art | Assets/Placeholders | Kenney Assets, Quaternius, Poly Pizza |
| 3D preparation | Modeling | Blender, then the two Mint tools for collision and budgets |
| 2D levels | Tile/Level Editors | LDtk, Tiled |
| Sound | Audio > Collections | Freesound, checking each file's license |
| Agent tooling | Code > AI | Entries that mention MCP, the protocol for giving agents tools |
| Shipped code to study | Complete Game Sources | Doom, OpenTTD |

These are my picks; the repository does not rank entries. Treat the AI section with care: 19 of its 35 entries are partially free, and it mixes generators, agent plugins, directories and two classic behaviour-tree libraries. Video production has no section.

To reuse the pattern for prompts, assets or agent skills:

- Store records as YAML or JSON and generate the Markdown. Add `license`, `engine`, `formats`, `last_checked` and `kind` fields.
- Check format, order, duplicates and HTTPS with a deterministic script. Leave relevance and description quality to an AI reviewer.
- Run a scheduled check over old links, since difference-only review never revisits them.

## Where to start reading

1. `README.md`, "Submission Rules" and "License Legends": the record format and entry criteria.
2. `README.md`, "Table of Contents": the whole taxonomy at a glance.
3. `AGENTS.md`: the canonical rules, exceptions and finishing checklist.
4. `.coderabbit.yml`: how those rules become review instructions and a merge check.
5. `README.md`, "Engines and Frameworks" and "AI": the largest section and one of the two that grew most in the visible history.
6. `.github/CONTRIBUTING.md`: compare it with `AGENTS.md` to see rule drift.
