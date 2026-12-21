# Audit Checklist for an Existing Project

1. **Read the Instructions out loud (mentally).** Are they specific, or generic filler? Generic = rewrite.
2. **Behavior/fact mixing?** Are there rules buried in Knowledge files, or reference data clogging Instructions?
3. **Contradictions?** Does Instructions say one thing and a Knowledge file imply another?
4. **Layer confusion?** Review your own system prompt to see what's already active at higher layers (Instructions for Claude, skills). Are Project Instructions duplicating any of that? Is something project-scoped that should be a skill (because it applies across multiple Projects)? Is something in a skill that should be project-scoped (because it only makes sense here)?
5. **Stale files?** When were Knowledge files last updated? Are any superseded?
6. **Missing anti-patterns?** Ask the user: "what does it keep getting wrong?" — then encode those as explicit Don'ts.
7. **Over-scoped?** Is this one Project trying to be three? Split it.
8. **Under-scoped?** Is the user compensating with long prompts every turn? Promote repeated context into Instructions.

For a new Project (Project coordinator and threads), also check:

9. **Written for threads?** Instructions that only describe a chat persona leave threads without a definition of done, a missing-access rule and go-ahead rules.
10. **Memory against instructions?** Read `MEMORY.md` and its files (**Project settings > Memory**). Promote stable rules into the instructions and delete the notes that contradict them.
11. **Local threads starved?** If threads on the user's computer keep missing facts, those facts live only in project memory, which such threads start without.
12. **Stale copies in Context?** Uploaded files stay as they were on the day of upload.
13. **Same failure in several threads?** That is one setup gap: fix it once in the instructions or the environment, then test with a single thread before resending the batch.

Present findings as a short list with severity, then propose a concrete rewrite.

