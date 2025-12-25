# Session Workflow Patterns

Common patterns for organizing Claude Code sessions.

---

## Pattern 1: Focused Task

Single task from start to finish.

```
Session Timeline
────────────────

1. START
   │
   └─ Clear goal stated

2. WORK
   │
   ├─ Research (subagent)
   ├─ Implement
   ├─ Test
   └─ Refine

3. END
   │
   └─ Task complete, /quit
```

**Best for**: Bug fixes, small features, reviews

**Duration**: 15-45 minutes

---

## Pattern 2: Exploration → Implementation

Research first, then build.

```
Session 1: Exploration
──────────────────────
- Use Explore agent
- Understand codebase
- Document findings
- Save to notes
- /quit

Session 2: Implementation
─────────────────────────
- Read exploration notes
- Implement solution
- Test
- /quit
```

**Best for**: Unfamiliar codebases, complex features

**Duration**: 2 sessions, 20-40 minutes each

---

## Pattern 3: Iterative Refinement

Build, get feedback, improve.

```
Session N
─────────
1. Review current state
2. Identify improvements
3. Implement changes
4. Test
5. Note remaining work
6. /quit

Session N+1
───────────
1. Read notes
2. Continue...
```

**Best for**: Complex features, perfectionist work

**Duration**: Multiple sessions

---

## Pattern 4: Parallel Workstreams

Delegate heavy work to subagents.

```
Main Session
────────────
     │
     ├──→ Subagent: Test suite
     │
     ├──→ Subagent: Security scan
     │
     └──→ Main: Quick fixes

     ←── Gather results
     │
     └── Synthesize and act
```

**Best for**: Comprehensive reviews, multi-faceted tasks

**Duration**: Single session, 30-60 minutes

---

## Pattern 5: Debug Cycle

Systematic debugging approach.

```
1. REPRODUCE
   │
   └─ Confirm the issue

2. INVESTIGATE
   │
   ├─ Read stack trace
   ├─ Check recent changes
   └─ Form hypothesis

3. FIX
   │
   ├─ Implement fix
   └─ Add test

4. VERIFY
   │
   ├─ Run tests
   └─ Check for side effects

5. DOCUMENT
   │
   └─ Note what was learned
```

**Best for**: Bug hunting, troubleshooting

**Duration**: Variable, usually 30-60 minutes

---

## Pattern 6: Code Review

Thorough review process.

```
1. PREPARE
   │
   ├─ Get PR details
   └─ Understand scope

2. ANALYZE
   │
   ├─ Logic check
   ├─ Security scan
   ├─ Style review
   └─ Test coverage

3. SUMMARIZE
   │
   ├─ Findings list
   ├─ Severity ratings
   └─ Recommendations
```

**Best for**: PR reviews, code audits

**Duration**: 20-40 minutes per review

---

## Pattern 7: Documentation Sprint

Create/update docs efficiently.

```
1. ASSESS
   │
   ├─ What exists
   └─ What's needed

2. DRAFT
   │
   ├─ Structure
   ├─ Content
   └─ Examples

3. REFINE
   │
   ├─ Review
   └─ Polish
```

**Best for**: README, API docs, guides

**Duration**: 20-45 minutes

---

## Pattern 8: Morning Setup

Start-of-day session pattern.

```
1. ORIENT
   │
   ├─ git status/log
   ├─ Check CI status
   └─ Review yesterday's notes

2. PRIORITIZE
   │
   └─ Decide today's tasks

3. EXECUTE
   │
   └─ Start first task
```

**Best for**: Daily workflow

**Duration**: 10 minutes setup, then focused sessions

---

## Pattern Selection Guide

| Scenario | Pattern |
|----------|---------|
| Simple bug fix | Focused Task |
| New codebase | Exploration → Implementation |
| Complex feature | Iterative Refinement |
| Comprehensive review | Parallel Workstreams |
| Production issue | Debug Cycle |
| PR review | Code Review |
| Writing docs | Documentation Sprint |
| Starting workday | Morning Setup |

---

## Combining Patterns

Patterns can nest:

```
Morning Setup
    │
    └─ Starts with Focused Task pattern
           │
           └─ Uses Debug Cycle for a bug
```

---

## Anti-Patterns to Avoid

### The Marathon
```
# ❌ 4-hour session
- Context exhausted
- Quality declining
- Fatigue setting in
```

### The Jumper
```
# ❌ Constant task switching
- Task A → Task B → Task C → Task A
- No task completed
- Context polluted
```

### The Wanderer
```
# ❌ No clear goal
- "Let's see what needs work"
- Unfocused exploration
- Nothing accomplished
```

---

## See Also

- [Session Management](Session-Management) - Overview
- [When to Restart](Session-When-to-Restart) - Session lifecycle
- [Task-Based Config](Session-Task-Based-Config) - Per-task setup
- [Context Optimization](Context-Optimization) - Manage context
