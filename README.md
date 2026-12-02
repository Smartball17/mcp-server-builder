# MCP Server Builder

A Manus Skill for designing, implementing, and validating MCP servers for Manus and other clients from documented APIs and authorized requirements.

## What it does

The workflow starts by checking whether a native Manus connector or existing tool already solves the need. It then scopes tools, resources, permissions, schemas, transport, errors, and tests against current MCP and SDK documentation. It distinguishes local tests from deployment and from a connection verified in Manus.

## Use it for

- Building an MCP server for a documented API or internal system.
- Improving an existing MCP server and validating an authorized test path.
- Planning server architecture, permissions, test coverage, and deployment readiness.

## Do not use it for

- Static review of an MCP configuration without building a server; use `mcp-security-review`.
- Wrapping an application as a CLI without an MCP requirement; use `agent-native-cli-builder`.
- Replacing a connector that already provides the required capability.

## Limits and safety

This Skill does not create a real server or connect to a backend by itself. It cannot infer missing API contracts or permissions, deploy hosting, access secret stores, or claim a Manus connection based on local tests. Dependencies, hosting, paid APIs, production data, and external side effects require explicit review and authorization. No production readiness, savings, or universal compatibility is claimed.

This 0.1.0 preview was structurally validated and manually reviewed against normal, blocked, negative-activation, privacy, permission, and cost scenarios. No real server was built or executed, and automatic activation and account installation were not verified. See [VALIDATION.md](VALIDATION.md).

## Package contents

- `skills/mcp-server-builder/SKILL.md` — runtime workflow.
- `skills/mcp-server-builder/references/current-docs-and-checklist.md` — official documentation links and implementation/validation checklist.
- `dist/mcp-server-builder-v0.1.0.skill` — importable package proposed for the release.
- `assets/` — project icon, favicons, and Academy thumbnail source and output. Artwork is not part of the runtime Skill.

## Installation

Use the `.skill` package only through a Manus installation/import path currently supported by your account. This release does not prove that the Skill is installed in any account. Check current Manus help for the available import flow.

## License

Proposed release license: MIT. See [LICENSE](LICENSE). The license is not final until the release payload is approved.
