# gherlein-bare-skills

Plain, agent-neutral skill directories (no plugin namespace), mirrored into each
agent's skills folder with skills-mapper (`sm sync`).

## Open issue: stale Superpowers dependencies

The Superpowers plugin was **intentionally removed** (2026-12-17), and the
`gherlein` plugin (gherlein-claude-plugin v1.14.0) no longer checks for it.
Several skills here still depend on `superpowers:*` skills and must be fixed:

| File | Dependency | Impact |
|------|------------|--------|
| `build-autonomous/SKILL.md` | Phase 0 hard-gates on `superpowers@` in `installed_plugins.json`; Phases B-E invoke `superpowers:brainstorming`, `writing-plans`, `subagent-driven-development`, `executing-plans`, `test-driven-development`, `systematic-debugging`, `verification-before-completion`, `finishing-a-development-branch`; writes to `docs/superpowers/specs/` and `docs/superpowers/plans/` | **Broken.** Stops at Phase 0 without Superpowers. Needs a decision: rebuild the pipeline on this repo's own skills, or retire the skill. |
| `test-as-guardrails/SKILL.md` | "Composes with `superpowers:test-driven-development`" | Dangling pointer; remove or repoint. |
| `engineering-principles/references/debugging-by-domain.md` | Defers core method to `superpowers:systematic-debugging` | Dangling pointer; inline the method or repoint. |
| `engineering-principles/SKILL.md`, `engineering-principles/references/review-safety-by-domain.md` | Pair with `superpowers:systematic-debugging` and `superpowers:requesting-code-review` | Dangling pointers; remove or repoint. |
| `README.md` | Describes `build-autonomous` as layered on the superpowers pipeline; says skills work best with the superpowers plugin | Update once the skills are fixed. |

Find every remaining reference with:

```
grep -rn superpowers --exclude-dir=.git .
```

When this is resolved, delete this section.
