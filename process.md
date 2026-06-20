# What Claude Code Actually Does (The Full Picture)

You need to understand every layer Claude Code touches. This section documents the complete lifecycle.

### 1.1 Startup & Initialization

When you launch `claude` in your terminal, the following happens before you even type a prompt:

```
Terminal: $ claude
         │
         ▼
┌─────────────────────────────────────────────────────┐
│  PHASE 0: INITIALIZATION                            │
│                                                     │
│  1. Load global config                              │
│     ~/.claude/settings.json                         │
│     ~/.claude/CLAUDE.md (personal rules)            │
│                                                     │
│  2. Load project config                             │
│     .claude/settings.json                           │
│     .claude/settings.local.json (gitignored)        │
│     .claude/.mcp.json (MCP server definitions)      │
│                                                     │
│  3. Load CLAUDE.md chain (merged into system prompt) │
│     ~/.claude/CLAUDE.md          ← global           │
│     ./CLAUDE.md                  ← project root     │
│     ./src/CLAUDE.md              ← directory-scoped  │
│     .claude/rules/*.md           ← modular rules     │
│                                                     │
│  4. Discover & connect MCP servers                  │
│     Read .claude/.mcp.json                          │
│     Start each server process / connect URLs        │
│     Register their tools into the tool list         │
│                                                     │
│  5. Load skills inventory                           │
│     .claude/skills/*/SKILL.md                       │
│     Skill descriptions → available for activation   │
│     Skill bodies load ON-DEMAND (not at startup)    │
│                                                     │
│  6. Register hooks                                  │
│     .claude/settings.json → hooks config            │
│     SessionStart hooks fire NOW                     │
│                                                     │
│  7. Load memory (if enabled)                        │
│     Auto-generated context from past sessions       │
│                                                     │
│  8. Build the tool list                             │
│     Built-in tools + MCP tools + Skill tool         │
│     Permission rules applied (allow/deny)           │
│                                                     │
│  9. Session ready — waiting for user input           │
└─────────────────────────────────────────────────────┘
```

### 1.2 The Complete Tool Inventory

Claude Code has 20+ built-in tools, organized by function:

```
╔══════════════════════════════════════════════════════════════╗
║  READING TOOLS (read-only, can run in parallel)             ║
╠══════════════════════════════════════════════════════════════╣
║  Read         │ Read file contents with line numbers        ║
║  Glob         │ Find files by pattern (**/auth.py)          ║
║  Grep         │ Search file contents for text/regex         ║
║  LS           │ List directory contents                     ║
║  NotebookRead │ Read Jupyter notebook cells                 ║
║  WebFetch     │ Fetch a URL and return contents             ║
║  WebSearch    │ Search the web                              ║
╠══════════════════════════════════════════════════════════════╣
║  WRITING TOOLS (stateful, run sequentially)                 ║
╠══════════════════════════════════════════════════════════════╣
║  Edit         │ Replace specific text in a file             ║
║  MultiEdit    │ Multiple edits to a file in one call        ║
║  Write        │ Create/overwrite an entire file             ║
║  NotebookEdit │ Edit Jupyter notebook cells                 ║
╠══════════════════════════════════════════════════════════════╣
║  EXECUTION TOOLS                                            ║
╠══════════════════════════════════════════════════════════════╣
║  Bash         │ Run shell commands (with permission check)  ║
╠══════════════════════════════════════════════════════════════╣
║  DELEGATION TOOLS                                           ║
╠══════════════════════════════════════════════════════════════╣
║  Task         │ Spawn a sub-agent (Explore/Plan/General)    ║
║  TaskCreate   │ Create async tasks with dependencies        ║
╠══════════════════════════════════════════════════════════════╣
║  PLANNING & STATE TOOLS                                     ║
╠══════════════════════════════════════════════════════════════╣
║  TodoRead     │ Read the internal task/todo list            ║
║  TodoWrite    │ Update the internal task/todo list          ║
║  Skill        │ Invoke a registered skill by name           ║
║  LSP          │ Language Server Protocol queries            ║
║  Monitor      │ Watch file/process changes                  ║
╠══════════════════════════════════════════════════════════════╣
║  MCP TOOLS (varies per project)                             ║
╠══════════════════════════════════════════════════════════════╣
║  mcp__*       │ Any tool registered by MCP servers          ║
║               │ e.g. mcp__github__create_issue              ║
║               │      mcp__postgres__query                   ║
╚══════════════════════════════════════════════════════════════╝
```

### 1.3 The Full Prompt Lifecycle (A to Z)

When you type a prompt and press Enter, here is every step in order:

```
YOU TYPE: "fix the login bug in auth.py"
   │
   │ ① UserPromptSubmit hook fires
   │   (can modify or block the prompt)
   │
   ▼
┌──────────────────────────────────────────────────────────┐
│  PHASE 1: METADATA CALLS (lightweight LLM — e.g. Haiku) │
│  These run in parallel:                                  │
│                                                          │
│  A. Title Generation                                     │
│     System: "Summarize this coding conversation           │
│              in under 50 characters"                      │
│     → "Fix login bug in auth.py"                         │
│                                                          │
│  B. Topic Detection                                      │
│     System: "Classify the topic of this request"         │
│     → "bug_fix"                                          │
│                                                          │
│  C. Cache Warm-up (suspected)                            │
│     A dummy request with the full system prompt + tool   │
│     list is sent to the heavyweight model to pre-fill    │
│     Anthropic's prompt cache. Its latency is hidden by   │
│     the metadata calls above.                            │
└──────────────────────────────────────────────────────────┘
   │
   ▼
┌──────────────────────────────────────────────────────────┐
│  PHASE 2: BUILD THE API REQUEST                          │
│                                                          │
│  The system prompt is assembled from multiple sources:   │
│                                                          │
│  system: [                                               │
│    { text: "You are Claude Code, Anthropic's official    │
│            CLI for Claude.",                              │
│      cache_control: "ephemeral" },                       │
│                                                          │
│    { text: "<MAIN SYSTEM PROMPT>                         │
│            ├── Identity & role                           │
│            ├── Tool usage rules                          │
│            │   'Avoid using Bash for find, grep, cat...' │
│            │   'Use dedicated tools instead'             │
│            ├── File editing guidelines                   │
│            ├── Sub-agent spawning rules                  │
│            │   'Use Task with Explore for broad search'  │
│            ├── Communication style                       │
│            ├── Environment info (cwd, OS, git status)    │
│            └── CLAUDE.md contents (merged chain)         │
│            </MAIN SYSTEM PROMPT>",                       │
│      cache_control: "ephemeral" }                        │
│  ]                                                       │
│                                                          │
│  messages: [                                             │
│    { role: "user", content: "fix the login bug..." }     │
│  ]                                                       │
│                                                          │
│  tools: [ <full 20+ tool definitions> ]                  │
│  stream: true                                            │
│  model: "claude-sonnet-4-..." or "claude-opus-..."       │
└──────────────────────────────────────────────────────────┘
   │
   ▼
┌──────────────────────────────────────────────────────────┐
│  PHASE 3: AGENTIC LOOP                                   │
│  (This is the core — repeats until task is done)         │
│                                                          │
│  ┌────────────────────────────────────────────────────┐  │
│  │  ITERATION 1                                       │  │
│  │                                                    │  │
│  │  → Send full context to LLM                        │  │
│  │  ← LLM responds (streamed via SSE):               │  │
│  │     ┌─────────────────────────────────────┐        │  │
│  │     │  content_block: thinking             │        │  │
│  │     │  "Let me find auth.py first and      │        │  │
│  │     │   read it to understand the issue"   │        │  │
│  │     ├─────────────────────────────────────┤        │  │
│  │     │  content_block: tool_use             │        │  │
│  │     │  name: "Glob"                        │        │  │
│  │     │  input: { pattern: "**/auth.py" }    │        │  │
│  │     └─────────────────────────────────────┘        │  │
│  │     stop_reason: "tool_use"                        │  │
│  │                                                    │  │
│  │  ② PreToolUse hook fires (can block/allow)         │  │
│  │  ③ Permission check (user approval if needed)      │  │
│  │  ④ Tool executes locally on your machine           │  │
│  │  ⑤ PostToolUse hook fires                          │  │
│  │  ⑥ Tool result appended to messages                │  │
│  └────────────────────────────────────────────────────┘  │
│                           │                              │
│                           ▼                              │
│  ┌────────────────────────────────────────────────────┐  │
│  │  ITERATION 2                                       │  │
│  │                                                    │  │
│  │  → Send FULL context (system + all msgs + result)  │  │
│  │    Token count grows with each iteration!          │  │
│  │  ← LLM responds:                                  │  │
│  │     thinking: "Found src/auth.py, let me read it"  │  │
│  │     tool_use: Read { path: "src/auth.py" }         │  │
│  │     stop_reason: "tool_use"                        │  │
│  │                                                    │  │
│  │  [hooks fire → tool executes → result appended]    │  │
│  └────────────────────────────────────────────────────┘  │
│                           │                              │
│                           ▼                              │
│  ┌────────────────────────────────────────────────────┐  │
│  │  ITERATION 3 (parallel tool calls)                 │  │
│  │                                                    │  │
│  │  ← LLM responds with MULTIPLE tool calls:         │  │
│  │     tool_use: Grep { pattern: "login", path: ".." }│  │
│  │     tool_use: Read { path: "src/session.py" }      │  │
│  │                                                    │  │
│  │  Both are read-only → execute IN PARALLEL          │  │
│  │  Both results appended together                    │  │
│  └────────────────────────────────────────────────────┘  │
│                           │                              │
│                           ▼                              │
│  ┌────────────────────────────────────────────────────┐  │
│  │  ITERATION 4 (sub-agent, if needed)                │  │
│  │                                                    │  │
│  │  ← LLM responds:                                  │  │
│  │     tool_use: Task {                               │  │
│  │       subagent_type: "Explore",                    │  │
│  │       prompt: "Find all auth-related files..."     │  │
│  │     }                                              │  │
│  │                                                    │  │
│  │  ┌──────────────────────────────────────────────┐  │  │
│  │  │  SUB-AGENT runs its OWN agentic loop:        │  │  │
│  │  │  • Gets its own system prompt                 │  │  │
│  │  │  • Gets restricted tool list (read-only)      │  │  │
│  │  │  • Uses lightweight LLM (Haiku)               │  │  │
│  │  │  • Loops: Glob → Read → Grep → Read → done    │  │  │
│  │  │  • Returns findings to parent agent           │  │  │
│  │  └──────────────────────────────────────────────┘  │  │
│  └────────────────────────────────────────────────────┘  │
│                           │                              │
│                           ▼                              │
│  ┌────────────────────────────────────────────────────┐  │
│  │  ITERATION 5 (the fix)                             │  │
│  │                                                    │  │
│  │  thinking: "Found the bug on line 42.              │  │
│  │   The session token check is using == instead      │  │
│  │   of a constant-time comparison..."                │  │
│  │                                                    │  │
│  │  tool_use: Edit {                                  │  │
│  │    file: "src/auth.py",                            │  │
│  │    old_text: "if token == stored_token:",           │  │
│  │    new_text: "if hmac.compare_digest(...):"        │  │
│  │  }                                                 │  │
│  │                                                    │  │
│  │  ② PreToolUse hook fires                           │  │
│  │  ③ Permission: "Allow Edit to src/auth.py?" → Yes  │  │
│  │  ④ File modified on disk                           │  │
│  └────────────────────────────────────────────────────┘  │
│                           │                              │
│                           ▼                              │
│  ┌────────────────────────────────────────────────────┐  │
│  │  ITERATION 6 (verify)                              │  │
│  │                                                    │  │
│  │  tool_use: Bash { command: "pytest test_auth.py" } │  │
│  │  → Tests pass                                      │  │
│  └────────────────────────────────────────────────────┘  │
│                           │                              │
│                           ▼                              │
│  ┌────────────────────────────────────────────────────┐  │
│  │  ITERATION 7 (final response)                      │  │
│  │                                                    │  │
│  │  ← LLM responds:                                  │  │
│  │     text: "Fixed! The login bug was caused by..."  │  │
│  │     stop_reason: "end_turn"  ← LOOP ENDS          │  │
│  │                                                    │  │
│  │  ⑦ Stop hook fires                                 │  │
│  └────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────┘
   │
   ▼
┌──────────────────────────────────────────────────────────┐
│  PHASE 4: POST-RESPONSE (lightweight LLM)                │
│                                                          │
│  Prompt Suggestions generated:                           │
│  → "Run the full test suite"                             │
│  → "Check for similar vulnerabilities"                   │
│  → "Add a regression test"                               │
│                                                          │
│  Stop hook fires                                         │
│  Session state saved                                     │
└──────────────────────────────────────────────────────────┘
   │
   ▼
TERMINAL: Shows response + suggestions
          Waiting for next prompt...
```

### 1.4 Hook Lifecycle Events (27+ Events)

Every hook event the dashboard should track:

```
SESSION LIFECYCLE          TOOL LIFECYCLE           CONTEXT LIFECYCLE
─────────────────          ──────────────           ─────────────────
SessionStart               PreToolUse               PreCompact
SessionEnd                 PostToolUse              PostCompact
Setup                      PostToolUseFailure       InstructionsLoaded
Stop                       PostToolBatch            CwdChanged
StopFailure                PermissionRequest        FileChanged
                           PermissionDenied
AGENT LIFECYCLE                                     CONFIG
───────────────            INPUT LIFECYCLE           ──────
SubagentStart              ────────────────          ConfigChange
SubagentStop               UserPromptSubmit
TaskCreated                UserPromptExpansion
TaskCompleted              Notification
TeammateIdle               Elicitation
                           ElicitationResult
```

### 1.5 Skill Activation Flow

```
User prompt: "create a React component for a dashboard"
   │
   ▼
Main LLM sees skill descriptions in system prompt
   │
   ▼
LLM decides: "This needs the frontend-design skill"
   │
   ▼
tool_use: Skill { name: "frontend-design" }
   │
   ▼
Claude Code loads .claude/skills/frontend-design/SKILL.md
   │  (skill body loaded NOW, not at startup)
   ▼
Skill instructions injected into context
   │
   ▼
LLM continues with skill guidance active
```

### 1.6 Context Growth Per Iteration

This is critical to understand — tokens compound:

```
Iteration 1:  ~8,000 tokens  (system prompt + tools + user msg)
Iteration 2: ~12,000 tokens  (+ tool result from Glob)
Iteration 3: ~18,000 tokens  (+ file contents from Read)
Iteration 4: ~22,000 tokens  (+ Grep results)
Iteration 5: ~26,000 tokens  (+ sub-agent findings)
Iteration 6: ~28,000 tokens  (+ Edit confirmation)
Iteration 7: ~32,000 tokens  (+ Bash test output)
─────────────────────────────────────────────────
Total API cost = sum of ALL iterations
              ≈ 146,000 input tokens for this task
```

When context gets too large → **compaction** triggers (PreCompact/PostCompact hooks fire).
