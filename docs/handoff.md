# What survives a switch between coding agents?

A voice command starts a task. The first engine reads a file and hits its usage limit. A second engine can open the same working directory, but it has no access to the first engine’s conversation. How much context does it need to continue?

I used the [dispatcher’s integration tests](../Tests/VoxRouterKitTests/FailoverTests.swift) to follow a single request, **“fix the parser”**, across that boundary. The router, event classifier and journal are real. Two scripted engines supply the responses. No code was sent to a model and no parser was edited.

## Follow the six events

These are the entries from one run of `handsOffAndCompletes`, with timestamps omitted. The percentages are test inputs.

| Step | Engine | Event | Detail |
| ---: | --- | --- | --- |
| 1 | Claude Code | `engine-start` | preferred engine claude at 10% |
| 2 | Claude Code | `action` | Read src/main.swift |
| 3 | Claude Code | `rate-limited` | You have hit your usage limit. |
| 4 | Codex | `engine-start` | preferred engine codex at 20% |
| 5 | Codex | `action` | Edit src/main.swift |
| 6 | Codex | `text` | Fixed the parser. |

The manifest ended with `succeeded on codex`. The test checks that the dispatcher switched once, in the expected direction, and returned the second engine’s summary.

**Why switch at 10%?** The router sees a snapshot taken before the attempt. The running process can report a limit that the snapshot misses. The [dispatcher](../Sources/VoxRouterKit/Dispatch/Dispatcher.swift) treats that event as a reason to ask the [router](../Sources/VoxRouterKit/Routing/EngineRouter.swift) for another engine. A compiler error takes a different path and ends the task.

## Check what the second engine receives

A green result alone could hide a restart from scratch. A companion test, `handoffCarriesContext`, captures the prompt sent to the second engine. It checks for the original task, the earlier file read, a progress message and an instruction to inspect the current files.

That last instruction matters. An agent can announce an edit and stop before writing it. The [journal](../Sources/VoxRouterKit/Dispatch/RunJournal.swift) records what the engine reported, while the working directory shows what actually changed. Session IDs stay with their own engines. Raw protocol messages stay out of the transcript.

## Reproduce the handoff

From the repository root on a Mac with a Swift 6 toolchain, run the focused tests.

```sh
swift test --filter 'FailoverTests|RunJournalTests'
```

The tests create temporary journals, inject quota snapshots and replace the process launcher. They need no microphone, provider login or running quota service. Look for the tests covering successful handoff, context transfer and genuine task failure. A fourth case exhausts both engines and expects the dispatcher to report that the run is blocked.

These tests establish the handoff behaviour. To assess the quality of a real repair, you would also need to inspect the resulting diff and run the affected project’s tests.

[Back to VoxRouter](../README.md) · [Journal format](../README.md#the-handoff-journal)
