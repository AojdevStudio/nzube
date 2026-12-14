# Nzube

Your intent, ready for your agent.

Nzube turns rough requests into execution briefs grounded in repository evidence, reference documents, and the user's preferred workflow.

## Starter kit status

This is a product and agent handoff, not a working application. No framework, provider integration, license, final visual concept, or store release has been selected or verified. Product name and target platforms are established. Prepared 2026-09-29.

## Start here

1. Extract the entire ZIP, including `.local/` and `.gitignore`.
2. Read `AGENTS.md`, then `.local/build-prompt.md`. Give that full prompt to the implementation agent in this folder.
3. The agent should read `docs/product/`, inspect the three concepts in `docs/design/concepts/`, and consult `.local/references/` as relevant.
4. Discover the live state of `AojdevStudio/nzube` before initializing or pushing a repository. Merge this kit into existing work carefully; do not overwrite an existing AGENTS.md or tracked files blindly.
5. Prove the platform and provider boundaries before choosing the implementation structure.

`.local/` contains the supplied private working resources. It is deliberately included in this handoff ZIP and excluded from Git by `.gitignore`. Do not publish this ZIP as a public release. Review redistribution rights before promoting any material into the tracked `references/` directory.

## Product scope

- macOS, Windows, Linux, iOS, and Android.
- App Store and Google Play distribution targets.
- Supported existing subscription access, subject to actual integration evidence.
- Read-only GitHub investigation, reusable guidance, context attachments, complete prompt generation and refinement.
- Local-first preference, no mandatory dependency on the other products in the family.
- Landing page remains a human-in-the-loop project.

## Contents

- `docs/product/`: product brief, requirements, input schema, family context.
- `docs/design/`: concept images and interpretation notes. None is approved as the final design.
- `docs/decisions/`: decision process and template; no fabricated architecture decision.
- `docs/research/`: feasibility questions and unverified compatibility matrix.
- `docs/landing-page/`: human-led website handoff.
- `references/`: source inventory and bundling rules.
- `evals/`: synthetic acceptance cases and a quality rubric, not test results.
- `.local/`: full build prompt, project instructions, original reference files, and a sample request.

Application directories should follow the architecture decision. This kit intentionally does not scaffold a framework.
