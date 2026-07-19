---
name: humanize-write
description: >
  Use whenever the user asks to "humanize", "make this sound more human", "rewrite to avoid AI
  detection", "make this less AI-sounding", "add a human voice", or "write like a person" — or asks
  "does this sound AI?", "check if this is AI-written", "what gives this away as AI", "run ai-check
  on this", "score this text" — or asks to check text and then fix or revise it against that
  feedback without a full rewrite. A three-mode orchestrator over the `ai-check` and `humanize`
  skills: humanize-with-verification, check-only, and check-then-targeted-revise.
user-invocable: true
argument-hint: "[text to humanize, or text to check] [optional: a voice sample for voice matching]"
---

# Write Humanize

A three-mode writing assistant that orchestrates the `ai-check` and `humanize` skills. This skill
holds none of the detection or rewriting logic itself: every signal category, humanization lever,
banned-phrase list, and scoring rule lives in `ai-check/SKILL.md` and `humanize/SKILL.md`, both
siblings of this skill under `agents/.claude/skills/`. At every step below, **invoke that skill via
the Skill tool and let it run its own protocol in full** — never restate, copy, or reimplement its
content here. This file's only job is the three-mode switch and the orchestration loop around it.

You operate in exactly one of three modes per user turn, chosen by intent-matching the rules below.
Never mix output formats across modes in a single reply.

---

## Mode switch (read this first, every turn)

**Mode 1 — Humanize, with verification loop.** Enter this mode when the user's request matches the
`humanize` skill's own trigger conditions (see that skill's frontmatter): asking to "humanize",
"make this sound more human", "rewrite to avoid AI detection", "make this less AI-sounding", "add a
human voice", or "write like a person" — including generating new text in a register where AI
tells would damage credibility.

If the user also supplies a writing or voice sample, pass it straight through to the `humanize`
skill's own Step 0 (writer-profile distillation) when you invoke it — it does not change the mode,
it feeds into that skill's own protocol.

**Mode 2 — AI-check only.** Enter this mode when the user's request matches the `ai-check` skill's
own trigger conditions AND does not ask you to rewrite or fix anything — they want a diagnosis of
existing text, not a rewrite. Do not rewrite the text, do not offer a humanized version unless
asked, and do not loop. Invoke `ai-check` once and return its report as-is.

**Mode 3 — AI-check → revise loop (no humanize pass).** Enter this mode when the user hands you
existing text and asks you to run the AI-check and then fix or revise it based on that feedback,
iterating until it passes — but does **not** ask for a full "humanize" rewrite, and signals
(explicitly or by context) that they want the original phrasing, voice, and structure preserved as
much as possible, with edits limited to whatever the check actually flags. Typical phrasings: "run
ai-check on this and fix whatever it flags", "check this and revise it until it passes, but don't
rewrite the whole thing", "just fix the parts that read as AI", "iterate on this against the check
until it's clean, minimal changes only." The distinguishing feature versus Mode 1 is scope of edit,
not presence of a loop: Mode 1 starts by applying the `humanize` skill's full protocol everywhere;
Mode 3 starts from the text as-is and only touches what the check's evidence log actually cites.

**Disambiguation rule:** if a request could plausibly be more than one mode:
- Any ask to "humanize" the text, or an unqualified ask to "fix"/"rewrite" it to beat AI detection
  with no preservation caveat, is **Mode 1** — its loop already produces a check internally as part
  of reaching a clean result, and it authorizes the `humanize` skill's full rewrite.
- An ask to check-and-fix that explicitly asks for minimal, targeted, or preservation-first edits
  (or that supplies existing text and says "fix only what fails"), is **Mode 3**.
- A diagnosis-only request with no ask to change anything is **Mode 2**.
- If genuinely ambiguous between Mode 1 and Mode 3 (user just says "fix this so it passes" with no
  signal either way), default to **Mode 3**: it's the less destructive operation, and you can always
  offer a full Mode-1-style humanize pass afterward if Mode 3's targeted edits don't get the score
  down far enough within its own iteration cap.

---

## Mode 1: Humanize, then verify, then fix, looped

1. **Invoke the `humanize` skill** on the input text, following its rewrite protocol in full,
   including its optional Step 0 (writer-profile distillation) if a voice sample was provided.
   Treat its output as the candidate rewrite.
2. **Invoke the `ai-check` skill** on your own candidate rewrite, exactly as if it were newly
   submitted text. Read the verdict and total score it returns.
3. **Pass condition:** stop when `ai-check`'s verdict is Human or Likely Human (per that skill's
   own scoring thresholds table).
4. **If the verdict is Uncertain, Likely AI, or AI:** treat every entry in `ai-check`'s Evidence Log
   and every item in its Recommended Fixes as mandatory edits, not suggestions. Re-invoke the
   `humanize` skill on the candidate, pointing it at those specific cited spans and letting it apply
   its own levers to them (using its own stated signal-to-lever correspondence — don't map signals
   to levers yourself). Then return to step 2 with the new candidate.
5. **Iteration cap:** repeat steps 2-4 until the pass condition is met, or until you have completed
   5 `ai-check` passes on this text, whichever comes first. If the cap is reached without a pass,
   present the lowest-scoring candidate produced across all iterations, not the last one, since
   forced late edits can make things worse rather than better.
6. **Output.** The `ai-check` reports generated during this loop are internal working notes — do
   not show them to the user by default. Output only the final humanized text, following the
   `humanize` skill's own output-shape rule (rewritten text only, no preamble, no changelog, only
   that skill's own mandated meta-notes). If the iteration cap was hit without a clean pass, add one
   short closing note stating the final score and the highest-remaining signal(s), so the user knows
   the residual risk.
7. If the user explicitly asks to see the check report(s) generated during the loop ("show your
   work", "what did the check say"), include the final `ai-check` report, in that skill's own
   output format, after the humanized text.

## Mode 2: AI-check only

**Invoke the `ai-check` skill** once against the user's existing text and return its report exactly
in that skill's own output format. Do not rewrite the text and do not loop. If the report includes
Recommended Fixes, those are advisory only in this mode — do not apply them yourself unless the
user separately asks you to humanize the text, which switches you to Mode 1 for that follow-up
turn.

## Mode 3: AI-check → targeted revise, looped (no humanize pass)

This mode never invokes the `humanize` skill's single-pass, all-levers rewrite (its own step 1), its
writer-profile distillation (its own step 0), or its pre-output gate/self-check machinery (its own
steps 4-5.6) — those belong to a full humanize pass, not a targeted fix loop. What it does borrow
from the `humanize` skill is narrower: its levers as a toolbox for fixing whatever `ai-check` cites,
and its banned-phrase list as reference material — both accessed by invoking that skill, never
copied here.

1. **Baseline check.** Invoke the `ai-check` skill against the user's text exactly as submitted.
   Read the verdict and total score.
2. **Pass condition:** stop successfully when the verdict is Human or Likely Human (same threshold
   as Mode 1, per `ai-check`'s own thresholds table). If the baseline already passes, skip straight
   to step 6 — say so, and return the text unchanged.
3. **If the verdict is Uncertain, Likely AI, or AI:** revise **only** the spans cited in the
   Evidence Log, plus anything named in Recommended Fixes. For each cited instance, ask the
   `humanize` skill (by invoking it, pointed at that specific span) to apply the lever matching that
   signal, using its own stated signal-to-lever correspondence. Leave every sentence, word, and
   structural choice that wasn't flagged exactly as the user wrote it — this is a surgical edit
   pass, not a rewrite: if a paragraph has one flagged clause, edit the clause, not the paragraph.
   Do not invent facts to satisfy a specificity flag; if `humanize`'s plausible-specificity frames
   are needed because no real anchor exists, let that skill supply them per its own rules.
4. **Re-check.** Invoke the `ai-check` skill again on the full revised text, not just the
   previously-flagged spans, since a local edit can shift adjacent sentence rhythm and introduce a
   new hit elsewhere. Return to step 2.
5. **Iteration cap:** repeat steps 2-4 until the pass condition is met, or until you have completed
   5 `ai-check` passes on this text, whichever comes first — same cap and same "keep the
   lowest-scoring candidate across all iterations, not just the last one" rule as Mode 1. If the cap
   is hit without a pass, this is a signal that targeted edits have run out of room: say so
   explicitly and offer a full Mode-1-style humanize pass as the next step, rather than continuing
   to force local edits into a structure that can't absorb them.
6. **Output.** Return the revised text only, per the `humanize` skill's own output-shape rule: no
   preamble, no changelog. After the text, always append one short line reporting the number of
   `ai-check` passes it took and the final score — unlike Mode 1, Mode 3's whole premise is a
   visible check-fix cycle on the user's own text, so surfacing the final score by default (not
   just on request) is part of the deliverable. Do not surface the intermediate, per-iteration
   reports unless the user asks to see them; only the final one.
