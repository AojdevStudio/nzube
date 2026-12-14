# Product brief

Status: agreed direction, implementation unstarted. Date: 2026-09-29.

## Purpose

Nzube helps people turn rough intent into clear, grounded instructions for their existing agents. The initial audience is people using coding agents across repositories and harnesses, including the owner. Success is a useful complete brief whose goals, evidence, constraints, verification, and stopping point survive handoff.

## User journey

Capture a structured request or rough notes → add reports, screenshots, or links → investigate relevant repository evidence with permission → select reusable reference guidance → generate → review/refine → copy or export.

The receiving agent need not share Nzube's context. The output must carry essential facts without claiming that the receiver can access Nzube's files or integrations.

## Scope

Desktop: macOS, Windows, Linux. Mobile: iOS and Android, intended for App Store and Google Play. Open-source intent; license not selected. Supported existing subscriptions are a requirement to investigate and prove, not an established universal capability. Separate API billing must be explicit.

Nzube stands alone. Integrations with Obi, Uche, Pulse, or Ncheta are possible future work, not mandatory installation dependencies. PStack is the owner's default workflow, but a general mode must work without it.

## Boundaries

The product does not execute coding tasks, mutate GitHub repositories, merge PRs, deploy applications, or dispatch agents in v1. The Done means field describes the receiving agent's endpoint. Landing-page creation stays human-in-the-loop.

## Unresolved decisions

Framework, local storage and migration design, provider integration routes, mobile companion requirements, final visual concept, license, signing, store accounts, sync, and release date remain undecided. Establish these through evidence; do not assume them from the mockups.
