# prompt-contracts

Stop vibe-prompting. Prompt Contracts make Claude build exactly what you mean.

A Prompt Contract is a 4-component specification that replaces vague instructions with enforceable requirements. It prevents Claude from building the right thing in the wrong stack, or the wrong thing beautifully.

**Core principle:** 60 seconds of specification saves 45 minutes of revert/debug cycles.

## The 4 Components

| Component | Question it answers | Without it, Claude will... |
|-----------|--------------------|-----------------------------|
| **GOAL** | What does done look like? | Wander toward "done enough" |
| **CONSTRAINTS** | What can't be crossed? | Reinvent your stack |
| **FORMAT** | What structure do I hand back? | Optimize for speed, not maintainability |
| **FAILURE CONDITIONS** | What breaks the contract? | Guess what "bad" looks like |

## Real-World Impact

- Undo/revert rate: ~1 in 3 generations → ~1 in 10
- Rounds to usable code: 3 average → 1.2 average
- CLAUDE.md violations: near zero with session handshake
- Prompts get *shorter* over time as CLAUDE.md holds permanent context

## Installation

```bash
# Add the marketplace
claude plugin marketplace add silvesterdivas/prompt-contracts

# Install the plugin
claude plugin install prompt-contracts@prompt-contracts-marketplace
```

## Usage

Once installed, invoke the skill in any Claude Code session:

```
/prompt-contracts
```

Or just start a session — the skill activates automatically when you're about to prompt for a non-trivial task.

## Template

```
[Task description]

GOAL: [Exact success metric — what does "done" look like?]

CONSTRAINTS: [Hard boundaries — stack, patterns, forbidden approaches]

FORMAT:
1. [File 1 path + type]
2. [File 2 path + type]
3. [Expected return shape if applicable]

FAILURE CONDITIONS:
- [Unacceptable output #1]
- [Unacceptable output #2]
- [Unacceptable output #3]
```

## License

MIT
