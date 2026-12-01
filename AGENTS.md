# Agent Instructions

Before starting any task in this repository:

1. Run `make agents/sync`. It writes the shared Plus3 IT instructions for this repository's tardigrade-ci version to `.agents/plus3it/AGENTS.md`.
2. Read `.agents/plus3it/AGENTS.md` and follow it together with this file. If the sync fails, tell the user, and don't guess the conventions.

These rules always apply, even without the shared instructions:

- Don't push, open pull requests, publish releases, or apply infrastructure changes unless the user asks. List those steps for a person in your final report.
- Don't edit files under `.agents/plus3it/`; they are generated and overwritten by the sync.

@.agents/plus3it/AGENTS.md


## Repository-specific

### Purpose

The formula sets Windows Update Agent registry values with Salt `reg` states. It has one state, `windows-update-agent`. It sets each registry value that has data in pillar, and it can remove undefined values. It restarts the `wuauserv` service when a value changes. It supports Windows only. CI tests it on `windows-2019` and `windows-2022`.

### Formula-specific files

- `windows-update-agent/map.jinja`: the list of supported registry keys and value names, with the type of each value. A pillar value is applied only for a key and value name listed here.
- `tests/pillar/test-empty/`: contains only `.gitkeep`. `test.yml` does not use it.
