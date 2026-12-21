# Seeding a Classic Cowork Project

This reference extends the main SKILL.md for **classic projects used with Cowork** — a project with a folder on the user's computer, scheduled tasks and its own memory. Read the main skill first; this file covers what's different. Chat and Cowork are one Claude now, so the same project also works in ordinary conversations; for the new version of projects, read `new-projects.md`.

## Context architecture

A classic Cowork project has a layered context system. Each layer adds specificity without replacing the others. In order of loading:

| Layer | Where to set it | Persistence | Scope |
|---|---|---|---|
| Instructions for Claude (Cowork's former Global instructions) | Settings > Your Claude | Permanent until edited | Every conversation on the account |
| Skills & Plugins | Customize in the sidebar | Permanent (toggled on/off) | Auto-triggered when relevant |
| Project Instructions | Project setup | Permanent until edited | Every task in this Project |
| Context sources | Project setup | Permanent until removed | Available to read on demand |
| Project Memory | Automatic | Persistent across tasks | This Project, plus account memory unless **Use account memory** is off |

A classic Cowork project can have three types of **context sources**, and they can be combined:

- **Local folder** — Claude reads and writes files directly on disk. The filesystem *is* the Knowledge base.
- **Linked chat project** — brings in files and instructions from an existing classic project, without duplicating setup.
- **URLs** — links to web pages, documentation, or live resources Claude can reference during tasks. Good for external style guides, API docs, or anything that should stay at its canonical URL rather than being copied locally.

### What the folder-based project adds

- **Direct file access**: Claude reads and writes local files. No upload/download friction.
- **Project memory**: Claude remembers corrections and preferences across tasks within a Project. By default the Project also shares account memory with conversations outside it; turn off **Use account memory** under **Memory** on the project's page to keep it separate.
- **Sub-agents**: Cowork can split work across parallel sub-agents. Context setup affects all of them.
- **Scheduled tasks**: Recurring tasks run automatically. Instructions need to be robust enough to work unattended.
- **Multiple context source types**: Local folders, linked chat projects, and URLs can be combined in one Project.
- **Saved to the account**: the project's name, instructions and memory live in the Claude account and appear on other devices; the folder and its files stay on the computer, and Claude reaches them only while Claude Desktop is open there.

## Extended context check

The main skill's Step 0 already covers inspecting the system prompt for active skills, connectors, and instructions. For a classic Cowork project, also check:

- **Folder structure**: If the user has pointed to a folder, inspect it via file system tools. Understand what's already there before recommending a structure.
- **Linked context sources**: Check whether linked chat projects or URLs are attached as context. These affect what needs to go into Instructions vs. what's already accessible.

**Then ask the user only what you can't determine yourself:**

- **"Will tasks in this Project run unattended?"** (Scheduled tasks, which can run in the cloud while the computer is off) — This is a planning decision, not system state. If yes, Instructions need to be more explicit because there's no human in the loop to catch ambiguity.

## Folder structure

A well-organized folder is half the context. Unlike project knowledge, where you upload curated files, Claude reads everything in the connected folder — so noise in the folder means noise in the context.

There's no single correct structure. Choose based on Project type:

### Output-oriented Projects (reports, content, deliverables)

```
project-name/
├── context/          # What Claude needs to know
│   ├── about.md      # Background, stakeholders, terminology
│   ├── examples/     # Few-shot examples of desired output
│   └── references/   # Style guides, specs, external docs
├── inputs/           # Source material for current tasks
├── outputs/          # Finished deliverables go here
└── archive/          # Past work — available but not foregrounded
```

**Why this works**: Clear separation between reference material (stable), current work (changing), and output (generated). Claude knows where to read and where to write. `archive/` keeps completed work accessible for memory without cluttering active context.

### Research/analysis Projects

```
project-name/
├── sources/          # Papers, data, raw material
├── notes/            # Intermediate analysis, working docs
├── findings/         # Synthesized results
└── context.md        # Single file: scope, methodology, key terms
```

**Why this works**: Research flows from raw → processed → synthesized. A single `context.md` keeps the overhead low for Projects where the "instructions" are mostly about methodology.

### Recurring/operational Projects (weekly reports, inbox triage)

```
project-name/
├── templates/        # Report templates, output formats
├── rules/            # Business rules, criteria, thresholds
├── history/          # Past outputs for consistency reference
└── staging/          # Current run's working directory
```

**Why this works**: Operational tasks need consistency across runs. `rules/` makes criteria explicit (and editable), `history/` gives Claude examples of what "correct" looked like last time.

### General principles

- **Name files descriptively**: `q3-sales-data.csv` beats `data.csv`. Claude uses filenames to decide relevance.
- **Keep `context/` (or equivalent) lean**: Everything there is potential context for every task. Stale or irrelevant files waste the context budget.
- **Separate inputs from outputs**: Claude should never accidentally overwrite source material.
- **Use markdown for context files**: Better readability for Claude than PDF or DOCX.

## Skills vs. Project Instructions

The main skill covers the general rule ("if you'd want it in a second Project, it's a skill"). Here's the nuance for agentic work:

**Skills are operational, not just advisory.** In a quick answer, a skill influences a response. In a longer task, a skill governs every file Claude creates, every sub-agent it spawns, every scheduled task it runs. This makes skill quality much more important — and makes it critical to chunk skills rather than building monoliths.

Recommended chunking:
- **Voice/style skill**: How Claude writes (applies to everything)
- **Format skill**: Output structure for a specific deliverable type (report, email, slide deck)
- **Domain skill**: Domain knowledge and terminology (applies across Projects in that domain)

Each stays focused. Claude never confuses which rules apply because each skill handles its own context.

**When to promote from Project Instructions to Skill**: If you catch yourself copying the same Instructions block into a second Project, it should have been a skill from the start.

## Memory and iteration

Project memory changes the seeding philosophy: corrections given inside a Project are kept for its later tasks. This makes iterative seeding more practical:

1. **Day 1**: Seed with Instructions and folder context. Keep Instructions at 80% — deliberately leave out edge cases you're not sure about yet.
2. **First few tasks**: Run representative work. Review outputs. Give explicit feedback: "Next time, do X instead of Y" or "When you see pattern A, always handle it as B."
3. **Memory accumulates**: Claude saves corrections automatically. Each session gets smarter within this Project.
4. **Promotion checkpoint** (after ~5 sessions): Review what memory has accumulated. Promote the most important patterns back into Instructions (where they're guaranteed to be loaded, not just remembered). Delete memory entries that are now redundant with Instructions.

This cycle is "seeding is iterative" — but with a mechanism (memory) that captures the iterations automatically instead of requiring the user to manually rewrite Instructions each time.

### Memory hygiene

- Memory is append-only in practice. If Claude learned something wrong, correct it explicitly ("Forget that. The rule is actually X.").
- Memory doesn't replace Instructions for critical rules. Memory might get crowded out in complex tasks; Instructions are always loaded.
- Different Projects have different memories. If a correction applies everywhere, it belongs in Instructions for Claude or a skill. With **Use account memory** on, check that a correction meant for one Project is worded so it stays there.

## Importing and upgrading

Both are manual steps in the app. Guide the user through them:

1. **Import from project** — in the **New project** dialog, next to **Start from scratch** and **Use an existing folder**. It copies files and instructions from another project. Linking that project as a context source keeps one copy instead of two.
2. **Layer audit** — after an import, check for:
   - Rules that belong in Instructions for Claude, because they apply in every conversation
   - Patterns that should be extracted into skills
   - Reference material that should be a live connector or URL link instead of a static file (e.g., Notion pages, Google Docs)
3. **Enable relevant plugins** — check under **Customize** whether a plugin covers ground the user was handling by hand.
4. **Upgrade to the new version** — when the work has outgrown a folder and keeps producing tasks, the project's page offers the upgrade. `new-projects.md` covers what moves and what to rework afterwards.

## Delivery checklist (classic Cowork project)

When shipping a classic Cowork project setup, deliver:

- The full Instructions as a code block (in English)
- Recommended folder structure with explanation of each directory's purpose
- List of skills/plugins to enable (with one-line justification each)
- Any updates needed to Instructions for Claude
- Recommended context files to create (e.g., `about.md`, `examples/`)
- URLs to link as context sources (external docs, style guides, live resources)
- A suggested first task to sanity-check the setup
- Whether scheduled tasks make sense for this Project, and if so, a draft schedule
