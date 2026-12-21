---
name: context-seeding
license: MIT
description: Set up or audit Claude Projects, both new ones with a Project coordinator and threads and classic chat/Cowork ones — instructions, context, memory. Use when the user creates or reworks a Project, asks what belongs in instructions versus knowledge, context or memory, or says their Project keeps forgetting things.
---

# Context Seeding for Claude Projects

A skill for turning a vague "I want a Project for X" into a Project that actually behaves the way the user wants on turn one — through deliberate Instructions and curated context.

## Which kind of Project

Claude Cowork and chat are one Claude (rolling out since September 2026; on Team and Enterprise behind the **Chat and Cowork unified** setting). The choice of mode is gone, a Project works in every conversation, and Cowork's "Global instructions" are part of **Instructions for Claude**. So "Claude.ai Project or Cowork Project?" is no longer the question. The question is which of two kinds of Project this is:

| | Classic project | Project (new version, public beta) |
|---|---|---|
| What it is | A workspace that groups conversations and reference files | One ongoing **project conversation** in which Claude, as **Project coordinator**, starts a **thread** per piece of work, runs threads in parallel and reports back |
| Where it lives | claude.ai chat and Cowork | claude.ai/code, the Code tab of the desktop app, the mobile app; also chat and Cowork where it has rolled out |
| Standing context | Project instructions and project knowledge; in Cowork also a local folder, a linked chat project, URLs and project memory | Project instructions, initial goal, project memory, Context (files, folders, Google Drive folders), repositories, cloud environment |
| Where work runs | In the conversation or Cowork task | Each thread is a cloud session, or a session on the user's own computer through Remote Control |
| Sharing | Team and Enterprise | Private to its creator |

A new Project has an **Overview** pane with a **Threads** tab; a classic one lacks both. In the **New project** dialog the **Project coordinator** toggle decides the kind, where it is shown. A classic project can be upgraded from its own page: the new Project gets copies of instructions, files and memory, and the original is archived. A new Project uses the plan faster than a single session, since every thread is a full session.

The launch post said "project chat" and "Library" where the docs now say "project conversation" and "Context". Labels, limits and availability keep moving: before quoting one to the user, check `code.claude.com/docs/en/claude-projects` (new) or the Help Center article "What are projects?" (classic).

**For a new Project** (what threads start with, the brief, where facts live, delivery): read `references/new-projects.md` after this file.

**For a classic Cowork project** (folder structure, iterative seeding through memory, import and upgrade): read `references/cowork.md` after this file.

## Mental model

Claude offers multiple context layers. Every layer has a scope — putting the right thing in the wrong layer is how Projects break.

| Layer | Scope | What goes here |
|---|---|---|
| Instructions for Claude (Settings > Your Claude; "profile preferences" in older UI) | Every conversation on the account | Identity, universal style, language defaults |
| Skills, plugins, connectors (Customize) | Account-wide, loaded when relevant; cloud threads get the ones enabled on the account | Reusable patterns: writing voice, report format, review checklists |
| Project instructions | Classic: every conversation in the Project. New: the Project coordinator and every new thread | Purpose, role, scope, project-specific behavior, anti-patterns |
| Project memory | New: notes Claude keeps as files; every cloud thread reads the `MEMORY.md` index when it starts. Classic: per-project memory in Cowork | Decisions, corrections and pitfalls that emerge while working |
| Repository `CLAUDE.md` (new Projects) | Every cloud thread that clones that repository | Rules about one repository: build, test, conventions |
| Knowledge: project knowledge (classic), Context (new), folder (classic Cowork) | Read on demand | Reference docs, examples, specs, source material |

**The cardinal rule**: behavior goes in Instructions (or a Skill or Instructions for Claude for cross-project behavior), facts go in Knowledge. Mixing them is the #1 reason Projects feel "off" — rules buried in a knowledge PDF get ignored, and reference data stuffed into Instructions burns context on every turn. Memory is the layer for what is learned along the way; once a memory note has proven stable and important, promote it into the Instructions.

### Where does this rule belong?

Before adding a line to Project Instructions, run this check:

- **Would you want this in every conversation, not just this Project?** → Instructions for Claude.
- **Would you want this same behavior in a second Project?** → It's a Skill. Extract it.
- **Is it specific to THIS Project's scope, role, or domain?** → Project instructions. Correct place.
- **Is it about one repository rather than the Project?** → That repository's `CLAUDE.md` (new Projects).
- **Is it a fact, not a behavior?** → Knowledge, or a memory note if it will keep changing. Don't waste Instructions tokens on it.

Duplicating rules across layers wastes tokens and risks contradictions. When in doubt, place it at the broadest applicable layer. Claude can review its own system prompt to see which account-wide instructions and skills are currently active — check there before adding something that's already covered.

## Workflow

Two paths, both starting with recon:

- **New Project** (seed from scratch): recon → steps 1–4 → Ship.
- **Existing Project that misbehaves** (audit & fix): recon → the **Audit path** → loop back through whichever build steps (Interview, Draft, Curate) need redoing → Ship.

### 0. Pre-seeding recon (both paths)

Before asking the user anything, gather existing context from every source available. The more you already know, the sharper your interview questions become.

**Self-check**: Inspect your own system prompt and available tools first. Identify the active Instructions for Claude, loaded skills, and connected MCPs/connectors. Anything already covered at these layers doesn't need to be repeated in Project Instructions — and knowing what's there shapes the interview.

**Past conversations**: Search chat history for conversations related to the Project's topic. These often contain implicit decisions, preferences, and pain points that never got written down. Extract anything that looks like a behavior rule, a scope decision, or a repeated complaint — these are interview shortcuts and anti-pattern candidates.

**Existing Project context**: If the user is reworking or extending an existing Project, review what it already holds: project knowledge or folder for a classic project; instructions, memory files (start at `MEMORY.md`), the Context tab and the repository list for a new one. From outside a Project you usually can't read any of this, so ask the user to paste the instructions and list the files. Note what's there, what looks stale, and what's missing. This feeds directly into the Audit path or saves you from recommending files the user already has.

**External knowledge bases** (Notion, Google Drive, etc.): Search for pages related to the Project's topic. What you find changes the interview:

- **Existing page on the exact topic** → skim it, then ask targeted questions instead of open-ended ones. You already know half the answers.
- **Related but not exact match** → note it as a Knowledge candidate and ask whether it should be included, excerpted, or ignored.
- **Nothing found** → proceed with the normal interview, but flag at the end: "there's no KB page on this yet — worth documenting after the Project stabilizes?"

This step is best-effort — use whatever sources are available. If none are, skip straight to step 1.

### 1. Interview before writing

Interview first. When the `grilling` skill is among your available skills, run the interview through it with the list below as the first frontier; otherwise ask the user in one batched, numbered message with a recommended answer each, until you can answer all of these. When someone else holds the answers, the `to-questionnaire` skill, if available, turns them into a form.

- **Purpose**: What is this Project *for*? One sentence. If the user can't answer this, the Project shouldn't exist yet.
- **Role**: Who should Claude *be* inside this Project? (Reviewer, collaborator, ghostwriter, research assistant, rubber duck, domain expert, etc.)
- **Scope boundary**: What is explicitly *out of scope*? What should Claude refuse or redirect?
- **Output shape**: What does a typical good response look like? Long-form prose? Code diffs? Checklists? Formal or casual?
- **Recurring context**: What information will Claude need to know on *every* turn? (These become Instructions candidates.)
- **Reference material**: What information will Claude need *sometimes*? (These become Knowledge candidates.)
- **Known failure modes**: Has the user tried this before and watched Claude screw it up? What did it do wrong? (Gold — these become explicit anti-patterns in the Instructions.)
- **Project type**: New Project (Project coordinator on) or classic? This determines the context architecture. Recommend new when the work keeps producing tasks; classic fits a plain reference-and-chat workspace, or one that has to be shared with other people. Then read the matching reference: `references/new-projects.md`, or `references/cowork.md` for a classic Cowork project.
- **Where threads run** (new Projects): in the cloud, on the user's own computer through Remote Control, or both? Which repositories, and which resources exist only on a machine (local database, GPU, game install, VPN)?
- **Go-ahead** (new Projects): what may a thread do unasked, and what needs a yes first — push, merge, publish, delete, spend?
- **Neighbours**: Which other Projects does the user run, and what belongs there instead of here? See "Several Projects side by side".

If the user already has a draft or an existing Project, skip to the Audit path below.

### 2. Research the domain

After the interview, but before drafting, search the web for best practices and known pitfalls relevant to the Project's purpose. The interview gives you enough context to search effectively — you know the domain, the role, and the failure modes.

Examples: if seeding a code review Project, look up current best practices for AI-assisted code review; if seeding a content writing Project, research current style guide conventions; if seeding a legal review Project, find common AI pitfalls in that domain.

Incorporate useful findings as candidate anti-patterns or Working Principles. Don't dump raw research — distill into actionable rules. If nothing useful turns up, move on.

### 3. Draft the Instructions

**Language rule**: Project Instructions are always written in English, regardless of the user's language or the Project's output language — Claude follows instructions most reliably in English, and it keeps the Project portable. If the Project should produce output in a specific language, state that as a Working Principle (e.g., "Always respond in German").

**Voice**: write Instructions in second person ("You are...", "You should..."). Imperative and specific beats descriptive and fluffy.

**Headings**: start at H2 — the Project name is already in the UI, so the building blocks sit at H2.

**Standard opening**: Every Instructions set opens the same way — a metadata block, then a short merged intro.

1. **A `<project_metadata>` block first.** This is machine-readable project identity plus pointers to where related context lives, so Claude knows which Project it's in and where to fetch or file related material. Populate it from recon (step 0 — the knowledge-base search). Include the fields that apply and omit the ones that don't (a work Project may have no notes folder; a throwaway Project may have no knowledge-base page):

   ```
   <project_metadata>
   Name: {project name}
   Emoji: {emoji}
   Type: {personal | work | community | ...}
   Notes Folder: {folder in the user's notes vault — omit if none}
   Knowledge Base Page: {page URL — omit if none}
   </project_metadata>
   ```

2. **Then a short, unheaded intro (2–4 sentences)** that fuses *what the Project is for* and *who Claude is in it* — purpose and role in one breath.

#### Building blocks

After the opening, Instructions are composed from the blocks in `references/building-blocks.md` — Working Principles, Context You Should Know, Out of Scope, Anti-patterns, Workflow, Output Format, References. Read it while drafting; order by importance and omit what does not apply.

**Length target**: 300–800 words for most Projects. If you're pushing past 1500, you're probably putting facts in that belong in Knowledge, or you're over-specifying behavior Claude already does by default. Instructions consume tokens on every turn — brevity is a feature.

**In a new Project** the instructions are a brief for the Project coordinator and for every new thread, with a hard limit of 16,000 characters: read `references/new-projects.md` for what that brief has to cover.

Done when the draft fits the length target and every line is a behaviour or an every-turn fact.

### 4. Curate the Knowledge base

For each candidate file, ask: **"Will Claude need this on *every* turn, *some* turns, or *rarely*?"**

- **Every turn** → it's not Knowledge, it's Instructions. Extract the essential bits and inline them.
- **Some turns** → perfect Knowledge candidate. Upload it to project knowledge (classic), add it to Context (new), or place it in the folder (classic Cowork).
- **Rarely** → leave it out. Let the user paste it when needed, or store it externally and link.

Done when every candidate file has an every/some/rarely verdict.

**What belongs in Knowledge**:
- Reference docs (API specs, style guides, glossaries)
- Source material (research papers, transcripts, existing drafts the Project works on)
- Examples of desired output (few-shot anchors)
- Structured data the Project queries against

**Keep out of Knowledge**:
- Behavior rules ("always respond in German") — goes in Instructions (or a Skill, or Instructions for Claude)
- Tiny snippets (< 1 page) — inline them in Instructions
- Stale or superseded material — retrieval will surface the wrong thing
- Giant dumps "just in case" — signal-to-noise matters, retrieval isn't magic
- Duplicate versions of the same document — pick one

**File hygiene**:
- Prefer markdown or plain text over PDF when possible (better retrieval)
- Give files descriptive names — `api-v3-reference.md` beats `doc1.pdf`
- Split huge files by topic if they cover multiple domains; keep cohesive files whole
- If a file has a structure Claude should understand (sections, schemas), state it explicitly in the Instructions under "Context You Should Know"

**In a new Project** Knowledge is spread over Context, repositories, project memory and each repository's `CLAUDE.md`, and threads on the user's own computer start without the memory: `references/new-projects.md` says what goes where.

### Audit path (existing Project)

When the user says "my Project isn't working well," run the checklist in `references/audit.md` instead of the build steps. Findings feed back into a rewrite, so loop through Interview/Draft/Curate as needed afterward.

### 5. Ship it (both paths)

Deliver:
- The full Instructions as a code block (in English), ready to paste into the Project instructions field (new Projects: **Project settings > General > Project instructions**; inside the Project, Claude can also set them when asked)
- A list of recommended Knowledge files (with one-line justifications for each)
- A list of things deliberately *not* included and why
- Optionally: a suggested first test prompt the user can run to sanity-check the setup
- For a new Project: see the delivery checklist in `references/new-projects.md`
- For a classic Cowork project: see the extended delivery checklist in `references/cowork.md`

## Several Projects side by side

A new Project belongs to one user and stands alone: it keeps its own instructions, memory and files, a thread can't move to another Project, and two Projects can't be merged. When the user runs several (a hub plus topic Projects, say):

- **Draw the border in each Project's instructions**: what belongs here, and which Project takes the rest. Otherwise the user re-explains the split in every conversation.
- **Share behavior at the account layer** — Instructions for Claude and skills — instead of copying blocks between Projects.
- **Share facts through something every Project can reach**: a knowledge base behind a connector, a repository, or a folder on the user's machine. Name it under References in each Project's instructions.
- **Scope by stream of work rather than by topic label.** A broad topic Project holds up while its tasks share repositories, context and rules. When the instructions start branching ("for X tasks…, for Y tasks…") or the memory fills up with one sub-area, split that area off.

## Knowledge-base integration (when available)

If the user works with a live knowledge base (Notion via its MCP, for example), treat it as a first-class source during seeding.

**Notion pages as Knowledge sources**: Notion pages generally should *not* be uploaded as static files into Project Knowledge — they go stale the moment someone edits them in Notion. Instead:

- **Reference them in Instructions** under "Context You Should Know" with their page ID or URL, and note that Claude should fetch fresh via the Notion MCP when needed.
- **Only snapshot into Knowledge** if the content is explicitly frozen (archived decision docs, historical specs) or if the user won't have MCP access in that Project.
- **One copy** — the live reference *or* a frozen snapshot; two versions make retrieval surface the wrong one.

**Cross-linking**: If the Project is tied to an organization, brand, or umbrella already documented in Notion, the Instructions should name the parent entity explicitly so Claude can fetch context on demand rather than having it all inlined.

**Post-seeding documentation**: After shipping the Project setup, consider whether the Project itself deserves a Notion entry — especially for long-lived Projects tied to ongoing work. A short page with purpose, scope, and a link back to the Project makes future seeding of related Projects much faster.
