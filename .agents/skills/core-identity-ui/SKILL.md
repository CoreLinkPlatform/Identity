---
name: core-identity-ui
description: "Identity theme and authentication UI development, security, accessibility, RTL and Persian writing."
---

# core-identity-ui

Read the repository's AGENTS.md when present, README, actual manifests, existing components and public design documentation before editing.

Preserve Keycloak theme contracts, login/account/email behavior, security-sensitive meaning, keyboard/focus and established brand assets. Verify normal, denied, expired and recovery flows; never expose tokens or change realm policy as a theme task.

- Prefer existing framework primitives and components; keep the change small, reviewable and tested. Do not install packages or change release workflows merely to apply this skill.
- Inspect actual UI, actor and purpose; retain clear primary actions, useful hierarchy, relevant empty/loading/error states, readable density and real content. Verify keyboard, focus, contrast, responsive layouts and mixed RTL/LTR when relevant. Do not invent colors, logos or design tokens.
- Write Persian for the intended audience: preserve meaning, facts, names, technical identifiers, URLs and version strings. Use natural Persian, consistent glossary and correct orthography. UI copy must describe the actual state and permitted next action; distinguish unknown, unavailable, zero, denied and completed. Never promise unavailable actions.
- Run existing relevant checks and inspect rendered evidence for UI changes; report any verification not run. Do not treat source-string assertions as behavioral or usability evidence.
- Authorized maintainers may consult the canonical private Core skill catalog for additional guidance, including N5 Product UI and Persian writing where relevant. Do not copy private source into this public repository; this local profile is independently usable and is not the N5 source package.
