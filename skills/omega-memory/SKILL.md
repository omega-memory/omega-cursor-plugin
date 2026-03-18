---
name: omega-memory
description: Query and manage OMEGA persistent memory — search past decisions, store new learnings, checkpoint sessions, and maintain context continuity across conversations
---

# OMEGA Memory Skill

Use this skill to interact with OMEGA's persistent memory system.

## Available Operations

### Query memories
```
omega_query("authentication decisions")
omega_query("what storage approach did we choose")
```

### Store a decision
```
omega_store("Chose Neon over Supabase for the auth database because of branching support", "decision")
```

### Store a lesson
```
omega_store("The build fails if NEXT_PUBLIC_ prefix is missing on client-side env vars", "lesson_learned")
```

### Session checkpoint
Save current session state so the next session can pick up where you left off:
```
omega_checkpoint("Completed auth flow, API routes tested, need to wire up the frontend form")
```

### Welcome briefing
Start every session with context from previous work:
```
omega_welcome()
omega_protocol()
```

## When to invoke this skill

- Starting a new session and need prior context
- About to make an architectural decision — check what was decided before
- Finished a task and want to preserve the reasoning
- User asks "do you remember" or "what did we decide about"
- Debugging an issue that may have been encountered before
