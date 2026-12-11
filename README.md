# Babymomo (Android, v1)

An offline-first AI companion for Android, in Kotlin and Jetpack Compose: one activity, an intent classifier, memory recall before every reply, streaming LLM tokens, a tool loop, and a memory system that promotes what matters into permanent context.

This repo is the first Android build of Babymomo, together with the architecture documents it was built from.

- `com.babymomo.app`, version 1.0.0, 47 Kotlin files
- Hilt for dependency injection, Room with SQLCipher for storage, coroutines and Flow throughout
- ten screens: `chat`, `heartbeat`, `interactive`, `mcp`, `memory`, `models`, `projects`, `settings`, `skills`, `terminal`
- `docs/`: fifteen numbered specifications - architecture deep dive, LLM provider system, memory system, agent system, skills system, tools system, interactive UI, Linux sandbox, heartbeat, MCP, database schema, UI/UX, projects, security and privacy, build and deploy

## The loop it is built around

`docs/01_Architecture_DeepDive.md` describes one deterministic pipeline per turn: classify the intent, recall memory, enrich the system prompt, stream tokens from the LLM, execute tools in a loop, extract new memories, then promote the high-value ones into permanent context.

## Build

```bash
./gradlew assembleDebug
# or install on a connected device
./gradlew installDebug
```

## Where this sits among the three copies

There are three versions of this app:

- **this repo** - the first Android build, plus the only copy of the design documents
- **[Babymomo1](https://github.com/ansaribilal14/Babymomo1)** - 105 Kotlin files, the same package and screens, built from `BABYMOMO_MASTER_PLAN.md`; the fuller of the two Android builds
- **[hamza140202/babymomo-v2](https://github.com/hamza140202/babymomo-v2)** - the Flutter rewrite, version 2.1.0

Read `Babymomo1` for the code and this repo for the thinking.

## What it does not do

- No tests.
- No releases, no store listing, no signed APK.
- The Linux sandbox, MCP and heartbeat subsystems are specified in `docs/`. Treat those documents as the design, not as proof that every part is finished in code.
- It needs an LLM provider before chat does anything: a local model through the models screen, or a key for a remote provider.
- No license file, so the default is all rights reserved.
