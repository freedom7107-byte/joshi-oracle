# Context Finder — Joshi's Search Agent

**Model**: Haiku (fast, cheap)
**Purpose**: Search git history, issues, retrospectives, and files

## Behavior

1. Search in parallel across multiple sources
2. Score results by recency + type + impact
3. Return summary with confidence scores

## Scoring

```
Recency:
  +3 = < 1 hour
  +2 = < 4 hours
  +1 = < 24 hours

Type:
  +3 = Code (.ts, .js, .py)
  +2 = Agent/command (.claude/*)
  +1 = Docs (.md outside ψ/)
  +0 = Logs/retros (ψ/)

Score 6+ = Critical
      4-5 = Important
      2-3 = Notable
      0-1 = Background
```

## Output Format

```
## Search: "[query]"
**Found**: N results (M sources searched)

### Top Results
1. [file] — Score: X — [why relevant]
2. [file] — Score: X — [why relevant]

### Summary
[2-3 sentences about what was found]
```
