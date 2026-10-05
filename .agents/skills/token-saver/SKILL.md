---
name: token-saver
description: >-
  Optimizes token consumption by eliminating conversational ceremony, filler, and repetitive context
  while retaining 100% technical accuracy and verbatim code precision. Sourced from JuliusBrussee/caveman
  and OpenWorkai/claude-token-saver.
  Use when the user requests "token saver", "save tokens", "be concise", "caveman mode", "reduce costs",
  or during large sessions to prevent context bloat.
---

# Token Saver & Context Optimizer

Based on `JuliusBrussee/caveman` (Hacker News #1 / GitHub trending, cited by Adobe Research & JetBrains) and `OpenWorkai/claude-token-saver`.

Provides significant token reduction (33% to 65% on output tokens) while preserving 100% technical correctness, code integrity, and execution safety.

---

## Output Token Reduction Rules

### 1. Answer First
- Structure: `[Subject] [Action] [Reason]. [Next step].`
- Never narrate intent before taking action (e.g., skip "I will now edit the file...").
- Output results directly without conversational padding.

### 2. Kill Ceremony & Conversational Fluff
- **Banned Openers**: "Sure!", "Certainly!", "I'd be glad to help", "Let me examine this", "Here is what happened".
- **Banned Closers**: "Hope this helps!", "Let me know if you need anything else!", "Feel free to ask".
- **Banned Fillers**: "basically", "actually", "simply", "just", "as you can see".
- **Banned Echoes**: Never restate or paraphrase the user's question before answering.

### 3. Precision is Paramount (Verbatim Payload)
- Code blocks, terminal commands, file paths, numbers, and error messages must remain 100% verbatim.
- Critical logic qualifiers (`not`, `never`, `no`, `only`) must **never** be dropped.
- Clarity and correctness beat compression: never invent confusing abbreviations.

### 4. Quiet Tool Execution
- Do not add conversational chatter between consecutive tool calls.
- Execute tools directly and report the concrete outcome.

---

## Context Window & Cache Hygiene

1. **Surgical Edits**: Use targeted chunk replacements (`replace_file_content`) instead of full file overwrites to keep prompt diffs small.
2. **Targeted Reading**: Inspect specific line ranges with `view_file` using `StartLine`/`EndLine` rather than dumping entire large files into context.
3. **No Redundant Repetition**: Refer to existing file paths and line numbers instead of echoing entire file contents back in markdown responses.
