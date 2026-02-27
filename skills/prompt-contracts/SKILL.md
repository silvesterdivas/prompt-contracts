---
name: prompt-contracts
description: Use when about to prompt Claude Code for a feature, endpoint, component, or any non-trivial task — especially when previous outputs used the wrong library, violated project conventions, added unrequested dependencies, or built confidently in the wrong direction.
---

# Prompt Contracts

## Overview

A Prompt Contract is a 4-component specification that replaces vague "vibe prompts" with enforceable requirements. It prevents Claude from building the right thing in the wrong stack, or the wrong thing beautifully.

**Core principle:** 60 seconds of specification saves 45 minutes of revert/debug cycles.

## When to Use

Use a Prompt Contract before any prompt where:
- Wrong stack/library = significant rework
- Output structure matters (modular vs monolith)
- Previous Claude sessions violated your CLAUDE.md conventions
- The task touches multiple files or services

Skip it for: single-line fixes, typo corrections, obvious one-liners.

## The 4 Components

### 1. GOAL — Define the finish line

State the exact success condition, not the task.

```
# ❌ Vibe
Add a subscription system to the app

# ✅ Contract
GOAL: Implement Stripe subscription management where users can
subscribe to 3 tiers (free/pro/team), upgrade/downgrade instantly,
and see billing status on /settings/billing.
Success = a free user can subscribe to Pro, see the charge on
Stripe dashboard, and access gated features within 5 seconds.
```

**Rule:** If you can't verify success in under 60 seconds, the goal needs tightening.

### 2. CONSTRAINTS — The walls that save you

Hard boundaries Claude cannot cross. Stack, patterns, forbidden approaches.

```
CONSTRAINTS:
- Convex useQuery for data — no polling, no SWR, no useEffect fetches
- Clerk useUser() for auth — never roll custom auth
- Redirect to /sign-in if unauthenticated
- Max 150 lines per component file
- No new npm packages without asking first
```

**Power move:** Keep permanent constraints in `CLAUDE.md` at project root. They load every session without repeating them.

### 3. FORMAT — Specify the structure you expect

Tell Claude exactly what files to produce and where.

```
FORMAT:
1. Page component in app/dashboard/page.tsx (server component wrapper)
2. Client component in components/dashboard/ProjectList.tsx
3. Convex query in convex/projects.ts
4. TypeScript types exported from convex/types/project.ts
5. Return type: { success: boolean, userId: string, error?: string }
```

Without format, Claude optimizes for speed — you get an 800-line god-component.

### 4. FAILURE CONDITIONS — The negative target

What makes the output unacceptable. Claude responds to explicit failure definitions like a production alert.

```
FAILURE CONDITIONS:
- Uses useState for data that should be in Convex
- Any component exceeds 150 lines
- Fetches data client-side when server-side is possible
- Uses any UI library besides Tailwind utility classes
- Missing loading and error states
- Missing TypeScript types on any function parameter
```

## Complete Contract Template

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

## CLAUDE.md: Permanent Constraint Layer

Create `CLAUDE.md` in your project root. This acts as a standing Prompt Contract — active every session.

```markdown
# CLAUDE.md — Project Constraints

## Stack (non-negotiable)
- Frontend: Next.js 14+ App Router, TypeScript strict
- Backend: Convex for real-time data, Supabase for auth + storage
- Auth: Clerk — never roll custom auth
- Styling: Tailwind only — no CSS modules, no styled-components

## Hard Rules
- Never install a new dependency without asking first
- Never modify the database schema without showing migration plan
- All API calls go through Convex functions — no direct client calls from components
- Environment variables in .env.local, never hardcoded

## Patterns
- Server components by default, client only when interactivity required
- Error boundaries on every route segment
- Zod validation on every user input
```

**Session handshake** — start every Claude Code session with:
```
Read CLAUDE.md and confirm you understand the project constraints before doing anything.
```

Claude echoes back the constraints. You both agree on reality. Then work begins.

## Quick Reference

| Component | Question it answers | Without it, Claude will... |
|-----------|--------------------|-----------------------------|
| GOAL | What does done look like? | Wander toward "done enough" |
| CONSTRAINTS | What can't be crossed? | Reinvent your stack |
| FORMAT | What structure do I hand back? | Optimize for speed, not maintainability |
| FAILURE CONDITIONS | What breaks the contract? | Guess what "bad" looks like |

## Common Mistakes

**Horoscope constraints:** "Use best practices" / "Make it clean" — these are vibes, not walls. Be specific.

**Missing the handshake:** Starting a session without confirming CLAUDE.md loads means constraints are invisible.

**Goal = task:** "Add error handling" is a task. "All form submissions show user-facing error messages within 200ms and log to Sentry" is a goal.

**No failure conditions:** This is the most skipped component and the highest-value one. Negative targets focus Claude like a production incident.

## Real-World Impact

With Prompt Contracts:
- Undo/revert rate: ~1 in 3 generations → ~1 in 10
- Rounds to usable code: 3 average → 1.2 average
- CLAUDE.md violations: near zero with session handshake
- Prompts get *shorter* over time as CLAUDE.md holds permanent context
