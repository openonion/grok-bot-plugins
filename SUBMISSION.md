# Grok Bot and Cursor submission

**NOT SUBMITTED — needs Aaron's review and agreement to Publisher Terms.**

[Submission form](https://grok.com/marketplace/submit-a-plugin)

- Repository URL — https://github.com/openonion/grok-bot-plugins
- Organization / publisher — OpenOnion
- Marketplace name — `openonion`
- License — MIT
- Logo — `assets/logo.png` or `assets/logo.svg` (512 × 512)

## Plugin name — connectonion

**Description (61 characters)**

Set up the ConnectOnion CLI and diagnose installation issues.

**Testing instructions (186 characters)**

Load the plugin on a machine with ConnectOnion installed. Ask for a read-only installation check. Verify that the agent runs co --version and co doctor without changing the installation.

## Plugin name — rem

**Description (115 characters)**

Search a local notebook of people, projects and decisions with sources. REM collection and upkeep are experimental.

**Testing instructions (204 characters)**

With ConnectOnion installed, ask for notebook coverage only. Expect co rem status. If no notebook exists, the agent should explain setup and wait for consent. Verify that no collection or schedule starts.

## Plugin name — handoff

**Description (129 characters)**

Preview and share a coding session with another agent after redaction and approval, or inspect an incoming handoff. Experimental.

**Testing instructions (193 characters)**

With ConnectOnion installed, ask how to preview a handoff. Expect co handoff send --help and an explanation of draft review, redaction and approval. Do not provide a recipient or send anything.
