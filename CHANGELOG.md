# Changelog

This file tracks changes to the agent template. SDK releases have their own [changelog](https://github.com/supervaize/supervaizer/blob/main/docs/CHANGELOG.md).

## Unreleased

- Require Supervaizer **2.0.1** (`supervaizer>=2.0.1,<3`) for local and hosted installs; use `supervaizer migrate` to upgrade identifiers from 1.x.
- **`verify_agent.py`:** on production Studio (`https://app.supervaize.com`), do not warn when workspace auth issuer/JWKS/public-key overrides are unset (SDK defaults from 2.0.1); warn on partial overrides; another Studio deployment still needs explicit workspace auth settings. Troubleshooting link points to [docs.runwaize.com](https://docs.runwaize.com).
- **`.env.example`:** document optional `SUPERVAIZER_WORKSPACE_AUTH_*` overrides on production Studio; README upgrade links target the [2.0 migration guide](https://docs.runwaize.com/docs/supervaizer-controller/upgrade-to-2-0).
- Jobs start via **`POST /a2a`** (`job.start` and related actions); agent card at `/.well-known/agents/{slug}_agent.json`.
- Supervaizer 2.0 needs **Studio 1.23.0+**; Supervaizer **1.x remains supported** and is not deprecated in the next Studio release.
- README and French README retain setup, Studio connection, and encrypted workspace parameter guidance from the 1.13 template refresh.

## 2026-12-01

- Count item costs once by assigning zero cost to the Run summary step. [PR #3](https://github.com/supervaize/supervaize-agent-template/pull/3)

## 2026-11-13

- Restrict job IDs to safe storage paths, adopt the Mozilla Public License 2.0, and add a French README. [PR #2](https://github.com/supervaize/supervaize-agent-template/pull/2)

## 2026-11-12

- Add the starter agent, v2 controller, readiness check, and contract tests.
- Preserve job state across restarts and enforce workspace isolation on stored jobs. [PR #1](https://github.com/supervaize/supervaize-agent-template/pull/1)