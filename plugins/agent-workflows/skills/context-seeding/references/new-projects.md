# Seeding a New Project (Project Coordinator and Threads)

This reference extends the main SKILL.md for the **new version of projects**: one project conversation, a Project coordinator, and threads that do the work. Read the main skill first; this file covers what's different.

Source of truth for labels and limits: `code.claude.com/docs/en/claude-projects`. Re-read it when a label here fails to match what the user sees.

## How a new Project is put together

| Part | What it is | Where it is set |
|---|---|---|
| Project conversation | One long-running session in which Claude acts as Project coordinator: it routes each message to a new thread, an existing thread, or answers in place. It sees what threads report back, and works from recent messages, recent threads and project memory | The Project's main view |
| Threads | Separate sessions with their own context window. A cloud thread works on its own branch; a thread on the user's computer is a Claude Code session connected through Remote Control | Started by the coordinator |
| Project instructions | Text sent to the coordinator and to every new thread, up to 16,000 characters | **Project settings > General > Project instructions**, or ask Claude in the Project to change them |
| Initial goal | The Project's one-line goal | **New project** dialog, later **Project settings > Memory** |
| Project memory | Notes Claude keeps as files. Every cloud thread reads the index `MEMORY.md` when it starts and opens other files as needed | Ask Claude to remember or forget; read and delete files in **Project settings > Memory** |
| Context | Files, folders and Google Drive folders the user added, plus files threads produced | **Context** tab in the Overview pane |
| Repositories | Cloned by every cloud thread, including each repository's `CLAUDE.md` | **Project settings > Environment** |
| Cloud environment | Network access, environment variables, secrets, setup script for cloud threads | **Project settings > Environment** |
| Models | **Coordinator** model; **Threads** model and effort level | **Project settings > General** |

Skills, plugins and connectors are account-level: cloud threads load the ones enabled under **Customize**. A thread on the user's computer uses what is installed on that machine.

## The brief: one text, many readers

Project instructions go to the Project coordinator and to every new thread, so each line has to make sense to a worker that has seen nothing else. On top of the building blocks, cover what Anthropic's own guidance asks of this brief:

- **Where the work happens**: repositories, the branch to start from, folders on the user's machine, where deliverables go.
- **Definition of done**: how a thread checks its own work before it reports.
- **When something is missing** (access, a secret, a tool, a connector): say exactly what is missing and stop. Substitutes, mocks and guesses cost more than the pause.
- **What needs the user's go-ahead first.**
- **Coordination**, addressed to the coordinator: when to start a thread and when to answer in place, how many threads at once, cloud or the user's computer by default, which model for which kind of task.

An edit to the instructions reaches new threads only; running threads keep the old text.

Coordination preferences the user merely mentions in the conversation land in project memory on their own. Write one into the instructions when it has to be worded exactly and hold from the first thread.

Models have their own settings, so the instructions carry only the exceptions ("use the largest model for concept work, the default for everything else").

## Where facts live, and the catch in each place

- **Context** holds files, folders and Google Drive folders. An upload is a copy: a later change on the user's machine arrives only when the file is uploaded again and replaced. For material that keeps changing, prefer a repository or a connector fetch.
- **Repositories**: add the one or two that nearly every task touches and name the others in the instructions; a cloud thread can add one to itself when its task needs it. A Project works without any repository: threads can still research, write, and run code in their sandbox, and deliver files to Context.
- **Repository `CLAUDE.md`**: rules about one repository (build, test, conventions) go here, since every cloud thread that clones it reads it.
- **Project memory**: seed it on purpose. Have Claude in the Project remember the decisions and pitfalls found in recon, and tell it to remember each correction made to a thread. It needs memory turned on in the account settings.
- **Threads on the user's own computer** start with the instructions but without the memory files loaded, and use that machine's skills, MCP servers and settings in place of the cloud environment. Whatever such a thread must know goes into the instructions, the repository's `CLAUDE.md`, or a file on that machine.
- **Cloud threads** receive a repository's code, `CLAUDE.md`, skills, agents and commands, and leave out its `.mcp.json` servers, hooks and permission rules. Their tools come from the account's connectors and from the cloud environment. List what the work has to reach: domains, secrets, command-line tools.

## Iterating

1. Seed instructions at 80 %, add repositories and Context, set the models.
2. Send one small piece of real work and open the finished thread: how did it report, what did it assume, what was out of reach?
3. Fix gaps once, in the instructions or the environment. A failure that repeats across threads is a setup gap.
4. After a few batches, read the memory files. Promote stable rules into the instructions and delete notes they now cover.

## Coming from a classic project

A classic project is upgraded from its own page. The new Project receives copies of the instructions, files and memory, an `UPGRADE-NOTES.md` lists what was skipped, and the original is archived and can be restored. Shared and archived projects stay classic. After an upgrade, re-run the layer check from the main skill: instructions written for a chat partner usually lack a definition of done, a missing-access rule and go-ahead rules.

## Delivery checklist (new Project)

- The full Instructions as a code block (in English)
- The one-line initial goal
- Repositories to add, and those to name in the instructions only
- Files and folders for Context, with a note on which ones go stale
- Memory seeds: a short list of "remember …" statements for the user to send, or to save yourself when working inside the Project
- Models for Coordinator and Threads, with effort level
- What the cloud environment has to allow or install; which tasks need the user's computer
- Scheduled tasks worth creating, if any
- One small piece of real work as the first thread, to be opened and read before the first batch goes out
