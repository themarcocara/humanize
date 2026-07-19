# /humanize-write

Routes to the `humanize-write` skill.

Read `../skills/humanize-write/SKILL.md` in full and follow its instructions exactly: determine
which of its three modes (humanize-with-verification, check-only, check-then-targeted-revise)
matches the user's request made with this command, then follow that mode's steps. That skill
delegates to `../skills/ai-check/SKILL.md` and `../skills/humanize/SKILL.md` on its own; don't
apply their logic yourself outside of what it directs.
