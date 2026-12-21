# Guides

*A living collection of working agreements learned through real projects.*

This repository documents practices that have proved useful while working on software, CAD, electronics, 3D printing, and other hands-on projects. Its purpose is to make decisions easier to understand, share, and revisit, including for our future selves.

These are **working agreements, not rigid rules**. They should help us build and learn, not create bureaucracy. Agreements evolve when experience gives us a good reason to change them.

## Principles

- **Enjoy the process.** Projects are part of life, not a race to finish everything.
- **Learn by doing.** Prefer small experiments that reveal how something works.
- **Be consistent.** Avoid rewriting existing work merely to satisfy a newly adopted convention.
- **Explain why.** Record the reasoning behind decisions, not only the outcome.
- **Separate facts from hypotheses.** Do not present an assumption as a verified result.
- **Keep changes small and reversible.** Use version control to preserve useful checkpoints.
- **Favor clarity over cleverness.** Prefer explicit interfaces, understandable names, and limited responsibilities.
- **Document enough to resume.** A project should be understandable after a long pause without reconstructing every conversation.

## Language of agreements

We use a small vocabulary inspired by [thoughtbot/guides](https://github.com/thoughtbot/guides):

| Word | Meaning |
| --- | --- |
| **Prefer** | Recommended approach; alternatives may be reasonable. |
| **Avoid** | Generally discouraged unless there is a good reason. |
| **Use** | Positive instruction for a practice we have adopted. |
| **Don't** | Reserved for a constraint we intend to treat as firm. |

A good exception is one whose rationale can be explained. We do not introduce rules merely to increase the number of rules.

## Project and evidence status

Keep the **state of the work** separate from the **kind of evidence** supporting it.

### Work status

| Status | Meaning |
| --- | --- |
| **Confirmed** | Implemented or verified, with its scope stated. |
| **Experimental** | Under investigation; results are not yet a final design. |
| **Planned** | Intended work, not yet implemented. |
| **Open** | Question or decision still unresolved. |
| **Retired** | Previously used or built, but no longer in service. |

### Evidence type

| Type | Meaning |
| --- | --- |
| **Manufacturer specification** | Stated by the manufacturer or supplier; cite the source. |
| **Measured** | Obtained from a physical measurement; record method and units. |
| **Observed** | Seen in a test, build, or operation; record conditions. |
| **Assumed** | Working hypothesis requiring verification. |

Evidence can include documentation, physical measurements, photos, CAD files, configurations, test results, and commit history. If evidence is unavailable, say so rather than inventing it.

## Working agreements by topic

### Documentation

- **Use** a project README as an entry point to its purpose, current state, and relevant resources.
- **Prefer** links to detailed studies, configurations, models, and evidence over duplicating them.
- **Preserve** historical context, including retired prototypes and abandoned ideas, while clearly distinguishing them from the current implementation.
- **Avoid** treating old plans, percentages, or example configurations as proof of present status.
- **Prefer** updating a living document rather than keeping multiple manually numbered “final” versions. Git preserves its evolution.
- **Document** decisions, open questions, and next steps so work can resume after interruptions.

### Git and experiments

- **Prefer** small commits that capture a coherent change or learning milestone.
- **Write** commit messages that explain intent.
- **Use** branches, stashes, or other reversible checkpoints when experimenting.
- **Prefer** testing an idea before consolidating it as a design decision.
- **Avoid** changing unrelated things merely because they could also be improved.

### Design, CAD, and electronics

- **Prefer** reusable, self-contained components with explicit interfaces.
- **Separate** component geometry from assembly placement and transformations.
- **Avoid** making a component depend on details it does not need to know.
- **Prefer** measured dimensions over nominal dimensions when fitting existing hardware; retain the nominal specification as a separate reference.
- **Use** controlled tests and geometry comparisons before committing to irreversible physical changes.
- **Document** actual wiring and installed hardware separately from proposed circuits and example configurations.

## How these guides evolve

1. Encounter a real problem or recurring decision.
2. Experiment, measure, discuss, or compare alternatives.
3. Record what was learned and what remains uncertain.
4. Propose a short agreement only if it would help in future work.
5. Revise or retire that agreement when new evidence warrants it.

Start small. Additional topic guides can be split into directories such as `documentation/`, `git/`, `design/`, or `electronics/` **when there is enough material to justify them**. There is no need to create empty categories in advance.

## Inspiration

- [thoughtbot/guides](https://github.com/thoughtbot/guides): a model for concise, consistent, revisable working conventions.
- Lessons from ongoing software development, printer conversions, CAD studies, and electronics projects.

This is an independent collection of agreements, not a copy of thoughtbot's guides. When incorporating third-party material, respect its original license and attribution requirements.

## License

Original material in this repository is shared under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). See [`LICENSE`](LICENSE) for the full terms. Third-party content, where present, retains its own applicable terms.

---

**Rule #0: Enjoy the process.**
