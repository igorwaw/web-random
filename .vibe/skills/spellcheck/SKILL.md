---
name: spellcheck
description: "Spellcheck and proofread content/posts/<arguments>/index.md. Follow these rules exactly:"
user-invocable: true
---

Spellcheck and proofread `content/posts/<arguments>/index.md`. Follow these rules exactly:

**Fix automatically (edit the file):**
- Spelling mistakes — use British English (e.g. civilised, colour, organise, centimetre, tyre, kerb, programme)
- Typos and repeated words (e.g. "with with", "the the")
- Leftover words that make no grammatical sense in context
- Missing articles or words where the omission is clearly accidental
- Em dashes (—) — replace with a spaced hyphen ( - )

**Leave untouched:**
- Words written in ALL CAPS — assume intentional for emphasis
- The author's voice, sentence structure, and phrasing
- Factual claims — that's handled by /factcheck, not this command

**Suggest but do not change:**
- Stylistic improvements (sentence restructuring, clarity, flow)
- Phrasing that is grammatically correct but awkward

After editing the file, output two sections:
1. **Fixed** — a bullet list of every change made, showing the before and after
2. **Suggestions** — a bullet list of stylistic observations, each with a short explanation

(This skill was migrated from a Claude Code command. The user invokes it
by typing /spellcheck followed by the arguments; "<arguments>" above refers to that
invocation text.)
