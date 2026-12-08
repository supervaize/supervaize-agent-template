# Changelog

This file tracks changes to the agent template. SDK releases have their own [changelog](https://github.com/supervaize/supervaizer/blob/main/docs/CHANGELOG.md).

## Unreleased

- Require Supervaizer 1.13.0 or later for local and hosted installs.
- Update the English and French setup instructions, including how to opt in to encrypted workspace parameters and pass them to a job's worker.

## 2026-12-01

- Count item costs once by assigning zero cost to the Run summary step. [PR #3](https://github.com/supervaize/supervaize-agent-template/pull/3)

## 2026-11-13

- Restrict job IDs to safe storage paths, adopt the Mozilla Public License 2.0, and add a French README. [PR #2](https://github.com/supervaize/supervaize-agent-template/pull/2)

## 2026-11-12

- Add the starter agent, v2 controller, readiness check, and contract tests.
- Preserve job state across restarts and enforce workspace isolation on stored jobs. [PR #1](https://github.com/supervaize/supervaize-agent-template/pull/1)
