---
name: lavish-check
description: Build a Lavish final-check artifact after implementation, diff the work against a frozen manifest baseline, reuse PLAN.md acceptance criteria, redact evidence, and run a Codex code-vs-plan review before final sign-off. Use when implementation reaches verification or when the user calls /lavish-check.
---

# Lavish Check

## Preflight: version drift check

Before anything else, run this once. It is stamp-gated to at most one network call every 30 days and exits silently in well under a second otherwise, so it costs nothing on a normal run:

```bash
python3 ~/Desktop/WORK/SKILLS/lavish/scripts/lavish-drift-check.py
```

If it prints a delta, surface it to the user in ONE line before doing anything else, for example: "lavish-axi auto-updated to <version>; <n> changes shipped, see the delta above." It fails open, so a network problem never blocks the run. Revert a bad release with `--revert`.

Use this skill after implementation to prove the work matches the reviewed plan.

## Start Baseline

For non-git folders, freeze a manifest before implementation:

```bash
python3 ~/.claude/skills/lavish-plan/scripts/lavish_plan_tools.py baseline "$PWD" .lavish/baseline-manifest.json
```

For git repos, still include untracked and generated files in the evidence, or use the manifest path for consistency.

## Final Check Workflow

1. Re-open `PLAN.md` and extract acceptance criteria, verification commands, boundaries, and out-of-scope items.
2. Run the verification commands. Redact each command output before embedding it:

```bash
python3 ~/.claude/skills/lavish-plan/scripts/lavish_plan_tools.py redact --allow-redacted < raw-output.txt > redacted-output.txt
```

3. Diff against the frozen manifest:

```bash
python3 ~/.claude/skills/lavish-plan/scripts/lavish_plan_tools.py diff-baseline .lavish/baseline-manifest.json "$PWD" > .lavish/final-diff.json
```

4. Build a markdown artifact with these tables: acceptance-vs-actual, gaps, out-of-scope-changes, and evidence.
4b. Lead the HTML twin with a result figure, visual-first (`lavish-design/references/visual-kit.md`): the plan's stage rail redrawn with each stage coloured by outcome (`ok` met, `bad` gap, `you` needs the owner), one short label per stage, and a 10-second tile row (Verdict, Met, Gaps, Needs you) above it. Author the figure by hand into the HTML twin after `render-html` runs, paste the `lavish-visual` block after the theme block, then run the layout gate. The tables stay below as evidence.
5. Render the HTML twin and run the 60 second layout gate:

```bash
python3 ~/.claude/skills/lavish-plan/scripts/lavish_plan_tools.py render-html .lavish/final-check.md .lavish/final-check.html --title "Final Check" --allow-redacted
python3 ~/.claude/skills/lavish-plan/scripts/lavish_plan_tools.py layout-gate .lavish/final-check.html --timeout 60
```

6. Run the three-brain code-vs-plan Codex review against the redacted artifact, `PLAN.md`, and the manifest diff. Save the exact review transcript and reviewer version output under `three-brain-out/lavish-final-check/`.
7. Write a final-check receipt bound to the plan, baseline manifest, current manifest, artifact, review transcript, and reviewer version:

```bash
python3 ~/.claude/skills/lavish-plan/scripts/lavish_plan_tools.py final-receipt \
  --root "$PWD" \
  --plan PLAN.md \
  --baseline .lavish/baseline-manifest.json \
  --diff .lavish/final-diff.json \
  --artifact .lavish/final-check.html \
  --review-transcript three-brain-out/lavish-final-check/review-transcript.md \
  --reviewer-version three-brain-out/lavish-final-check/reviewer-version.txt \
  --verdict APPROVED \
  --criteria-met yes \
  --out-of-scope-changes no \
  --output three-brain-out/lavish-final-check/final-check-receipt.json
```

8. Pass only when the final-check receipt has `"pass": true`.
9. Open or resume the Lavish review surface:

```bash
npx -y lavish-axi@0.1.98 .lavish/final-check.html
# Reply to the user in the browser and keep the loop going:
npx -y lavish-axi@0.1.98 poll .lavish/final-check.html --agent-reply "Applied: <what changed>"
# When not about to wait for more feedback (final hand-back), use: npx -y lavish-axi@0.1.98 reply .lavish/final-check.html --agent-reply "..." (exits 0 only after the server accepts).
# For a longer reply use --agent-reply-file <path> (- reads stdin); the two flags are mutually exclusive.
```

Generated HTML, manifests, receipts, and review logs must be kept local, mode 600 where possible, and excluded from git.

<!-- lavish-skill-revision: 2026-09-20-0174 -->
