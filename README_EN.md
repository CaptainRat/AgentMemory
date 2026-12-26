<p align="center"><strong>AgentMemory</strong></p>

[简体中文](README.md) · English

**Personal memory you keep locally and carry across AI assistants.**

Pick up yesterday’s work with another assistant. Let it read a page of recent activity and follow a link to the decision that matters. A single assistant can use the library. Several can share summaries while keeping separate timelines.

> Selective reading relies on [Obsidian heading and block references](https://obsidian.md/help/links). A reader can follow a project link to one experiment and send only that passage to the model, saving tokens on repeated reads. Use an Obsidian integration or a compatible local tool that resolves links and extracts sections.
>
> For compact timelines, try `Memory language (language): Simplified Chinese (zh-Hans)` and `Writing style (style): Classical Chinese (classical)`. Shorter phrasing preserves the chosen level of detail. Token savings depend on the model.

# Quick start

Download the framework. Give the following prompts to assistants with access to the relevant files and conversations. Set up once, then record and consolidate on demand or on a schedule. Keep personal data outside the public checkout. Copy framework files and Template/ without .git. Rules and templates are in Simplified Chinese. Ask AI to localize labels while retaining keys, identifiers and links.

| When | Prompt |
|---|---|
| First use | Read Initialization in README_EN.md. Show me the options and your recommendations. Wait for confirmation before creating my library. |
| Add an assistant | Follow [Onboarding](AI_GUIDE.md#接入助手). Check access and register only a new history source. |
| Starting a conversation | Follow AI_GUIDE.md in my library. Read the overview and retrieve relevant memories as needed. |
| Next day or every few days, for each assistant | Log your own activity through yesterday. Skip processed dates and report gaps. |
| After new entries, with one assistant | Merge unprocessed timeline entries and flagged corrections into existing summaries. Update affected layers and report coverage. |

Passages sent to cloud models may leave your device. Files alone cannot collect chats or schedule tasks.

For automatic loading, add this to the assistant’s global instructions where supported (replace the path): **At session start, follow <private library>/AI_GUIDE.md and read the overview. Follow links as needed.** Test each layer, heading extraction and history access separately. Read-only access needs no timeline.

# Memory layers

```mermaid
flowchart TD
  A["Overview (L1_Abstract)"] ~~~ B["Domains (L2_Domains)"]
  B ~~~ C["Topics (L3_Topics)"]
  C ~~~ D["Timeline (L4_Timeline)"]
  O["Personal overview"] --> P["Garden"]
  O --> Q["Game development"]
  O --> R["Life"]
  P --> S["Sowing"]
  P --> T["Irrigation"]
  Q --> U["Scene layout"]
  R --> V["Cycling"]
  S --> W["`Assistant A · May 1
Sowed hydrangea seeds`"]
  T --> X["`Assistant A · May 2
Checked soil moisture`"]
  U --> Y["`Assistant B · May 3
Adjusted scene lighting`"]
  V --> Z["`Assistant A · May 4
Cycled 5 km and bought
a watering can at the market`"]
  T -.->|"Milestone: bought a watering can"| Z
  classDef entry font-size:12px
  class W,X,Y,Z entry
  classDef labelOnly fill:transparent,stroke:transparent
  class A,B,C,D labelOnly
```

Follow the arrows from an overview to the evidence behind a decision. The bottom row shows excerpts. All three dates for Assistant A can share a single volume.

| Layer | What it holds | When to read it |
|---|---|---|
| Overview (L1_Abstract) | One page of background, current priorities, preferences and coverage dates | Start a conversation or jump to active work |
| Domains (L2_Domains) | Goals, progress and links to topics such as sowing and irrigation under Garden | Check the overall state of a project |
| Topics (L3_Topics) | Current conclusions, reasoning and dated milestones, grouped under stable subheadings | Learn when work began, why a plan changed or who contributed |
| Timeline (L4_Timeline) | Events, results and source links organized by assistant, date and category | Verify a particular day, exchange or test |

**One event can support multiple topics.** Record May 4 once under Life::Cycling. Cycling cites the distance, while Irrigation cites the same entry for the watering can. A milestone is a dated item or subheading within a topic. It needs no extra file or layer.

## Two ways to record memories

**Ask an assistant to summarize work you did together, or tell it about something you did on your own.** The first draws on conversations and work records the assistant can access. The second relies on your account. Both can go into the same timeline.

### Example 1 — Let an assistant review a work session

On May 3, you and Assistant B work on lighting a game scene.

> **You** — The view outside the window is washed out, but the room is too dark. What should I change first?<br>
> **Assistant B** — Lock the exposure and keep the camera still. Then adjust just the indoor fill light so you can compare screenshots.<br>
> **You** — I tried it. The view outside looks good now, but it’s still too dark under the desk. Let’s pick up there next time.

The next day, just ask the assistant to summarize yesterday’s work. It can use the exchange to write a timeline entry (L4_Timeline) without asking you to retell it.

```md
# 2025-05-03

## Game_development::Scene_layout

- To balance the room and the view outside, the assistant suggested fixing exposure and camera position before adjusting fill light. The user reported that exterior detail returned but the area under the desk remained too dark.
```

During consolidation, the Scene layout topic (L3_Topics) gains a milestone:

```md
- 2025-05-03 Exterior detail restored. Check shadows under the desk next. [[L4_Timeline/Assistant B/Assistant B-001#2025-05-03#Game_development::Scene_layout|Lighting test]]
```

A different assistant can pick up the open question and follow the link to distinguish the suggestion from the result you observed.

### Example 2 — Tell an assistant about your day

Assistant A did not join your ride on May 4. When you get home, you say:

> Please remember that I cycled 5 km today and bought a watering can at the market for the hydrangeas on my balcony.

Assistant A uses your account when it records the day.

Here is a simplified Garden::Irrigation note. Each milestone captures only the relevant detail. Follow its link to read the full event.

```md
# Irrigation
## Current plan
Water seedlings by hand for now.

## Milestones
- 2025-05-02 Checked soil moisture. [[L4_Timeline/Assistant A/Assistant A-001#2025-05-02#Garden::Irrigation|Inspection]]
- 2025-05-04 Bought a watering can. [[L4_Timeline/Assistant A/Assistant A-001#2025-05-04#Life::Cycling|Purchase]]
```

The second link selects a volume, date and category heading. The text after the pipe is its display label. The target entry reads:

```md
# 2025-05-04
## Life::Cycling
- The user cycled 5 km and bought a watering can at the market for the balcony hydrangeas.
```

For work spanning several days, summarize the date range and link the relevant entries from each assistant. Resume an existing topic under its original heading. Describe collaboration only when the evidence supports it, and preserve the reasoning behind disagreements. To find the purchase, follow the irrigation milestone. To review May 4, use the volume index and date heading.

# User guide

```mermaid
flowchart TD
  A["Initialize once"] --> B["Read overview and relevant sections"]
  B --> C["Work or chat with AI"]
  C --> D["Each assistant logs its timeline (L4_Timeline)"]
  D --> E["One assistant merges changes into topics (L3_Topics)"]
  E --> F["Refresh affected domains (L2_Domains)"]
  F --> G["Refresh overview (L1_Abstract)"]
  G --> B
  C --> B
  H["Optional imported summary"] --> E
```

Have several conversations before recording, and record several times before consolidating. Retrieval follows links down. Summaries flow up.

## Initialization

[Framework version](VERSION) · [Changes and migration notes](CHANGELOG.md). For new libraries, set framework_version in CONFIG.md from the first line of VERSION. Before upgrading, compare installed and target versions and review all intervening migration notes. Record the new version only after validation. For unversioned libraries, inspect differences without guessing a version.

Check the destination. Preserve existing settings and report incomplete or older installations before making changes. Present all options and recommendations together in the user’s language, based on stated preferences and verified settings. Wait for confirmation.

| Setting | Options and suggested defaults |
|---|---|
| Memory language (language) | Any language with a BCP 47 tag such as zh-Hans, en or ja. |
| Time zone (timezone) | An IANA name such as Asia/Shanghai. Apply the offset for the event date. |
| Timeline name | Propose a name on first use. If the user skips naming, pick a stable, unique, filesystem-safe name, report it and reuse it. |
| Domain default (default_detail) | off, brief, standard (suggested), detailed |
| Domain overrides (domain_detail) | Same choices per approved name. Leave empty by default. |
| Miscellaneous (misc_detail) | Same choices. Suggest off. |
| Writing style (style) | For Chinese, modern (plain) by default or classical (classical). Omit for other languages. |
| Images (images) | Currently disabled (off). |
| Cutoff (cutoff) | Through the previous complete local day (previous_day). |
| File size limits (soft_limits) | Adjustable per file. Overview (L1_Abstract) 24 KiB, domains (L2_Domains) 128 KiB, topics (L3_Topics) 512 KiB, timelines (L4_Timeline) 2 MiB. Condense the overview. Start new domain or topic volumes if still over after editing. Split timelines after complete days. Actual sizes vary. |

1. Keep the framework files and [Template](Template/) at the root. For a new library, remove the final .template extension when generating CONFIG.md, CATALOG.md and SYNC_LOG.md. Never apply templates over existing data during upgrades.
2. Replace all double braces with confirmed values. Translate labels while preserving identifiers. Omit style for non-Chinese languages. Use default_detail as the sole domain default and one domain_detail line per approved exception. Keep names and links in the catalog. Register assistants in the log and volume paths, with separate registration, coverage and consolidation rows per assistant.
3. Create all four directories. Use Overview.md.template for L1_Abstract/Overview.md (localize the filename as needed). Add domains and topics on demand. Use the zero-byte Timeline.md.template for L4_Timeline/Name/Name-001.md. Leave it empty until the first entry. Check placeholders, paths and links, report results and perform the scheduling check below.
4. With permission, seed the library from an existing summary. Place each useful fact in its relevant entry. Later events need their own evidence.

## Tracing imported facts

Suppose an old summary mentions hydrangeas on the balcony, and a later timeline entry mentions buying a watering can. Keep the claims separate under Irrigation.

- Hydrangeas grow on the balcony. [Imported from the previous assistant’s summary, date unknown.]
- Bought a watering can on May 4. [Link to the cycling entry for that day.]

Each note applies only to the adjacent claim. Keep the original attribution when merging, and link new developments to their own entries. Preserve the correction history if the claim changes. Remove the attribution if the claim is deleted. The import date cannot establish when the hydrangeas were planted. Never invent earlier entries or verified coverage.

## Reading and recording

Use the [daily guide](AI_GUIDE.md) to narrow by date, topic or assistant. No full scans by default. Each assistant follows the [recording rules](MEMORY_RULES.md) for accessible conversations. Skip empty date headings. Consult coverage to distinguish no activity, activity without qualifying entries, missing sources and unchecked dates.

In Obsidian, `#2025-05-04#Life::Cycling` selects a nested heading. Use `::` only in heading chains within a date. Formal names use underscores for spaces and retain hyphens, e.g. `Game_development::Real-time_rendering`. Follow [naming rules](MEMORY_RULES.md#分类名). Without Obsidian, extract just that section locally. Whole-file readers should use smaller volumes or request an excerpt before loading history.

Use Domain and Topic templates for new notes. Keep one top heading per subtopic, or the topic name if undivided. Adapt secondary headings. The log tracks continuous checks, latest entries and consolidation separately. Leave gaps open. Resume interrupted runs by checking existing edits before advancing progress.

## Incremental consolidation

Use one assistant at a time. Follow the [summary rules](MEMORY_SUMMARY_RULES.md) from each checkpoint. Merge new entries and corrections into existing topics, then refresh affected domains and the overview. Preserve valid information found only in imported summaries. Avoid rereading the full history. Advance checkpoints only on success.

## Optional scheduling

Always check and report scheduling support, background access to the library and conversations, and existing tasks visible during setup. Mark unverified capabilities as unknown. Confirming configuration does not authorize task creation. Propose recording first and consolidation second with time zone and frequency. Ask about existing jobs on other platforms to avoid duplicates. Obtain explicit consent for each task before creating it and verify the result. Manual operation remains available.

# Updating AgentMemory

Specify a trusted release. If the destination is unclear, the assistant asks which library to update at that point. No path setting is needed. Follow [AI_GUIDE.md](AI_GUIDE.md) to compare, merge and verify. Alternatively, review differences and replace only changed framework documents by hand. Preserve settings, catalog, progress and memories. Framework upgrades and memory consolidation are separate operations.

[MIT license](LICENSE)
