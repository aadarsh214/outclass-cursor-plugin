# Outclass for Cursor

Outclass is an AI UI/UX design generator and frontend design plugin for Cursor. Create high-fidelity mobile apps, websites, SaaS dashboards, landing pages and interactive prototypes with Outclass design skills and MCP integration. Turn ideas into visually distinctive interfaces and hand off editable designs to Figma.

[Outclass.design](https://outclass.design) · [Cursor Marketplace](https://cursor.com/marketplace)

## What is included

- `skills/outclass-design/SKILL.md`: design workflow for visual exploration, multi-screen consistency, reference fidelity, and design review.
- `.mcp.json`: remote connection to https://outclass.design/mcp.
- `.cursor-plugin/plugin.json`: single-plugin metadata for Cursor.

## Getting started

1. Import or install this repository using Cursor's supported plugin workflow (see [Cursor plugin documentation](https://cursor.com/docs/plugins)).
2. Enable the Outclass MCP connection and complete authentication if prompted. Never paste access tokens into chat or commit them to this repository.
3. Ask Cursor to design an app or website with Outclass, and open the project link returned by the service.

## Example prompts

- Create a coherent six-screen mobile finance app in Outclass.
- Refine my existing dashboard using the attached reference and preserve its navigation.
- Design a responsive landing page with a distinctive visual identity and realistic content.

## Validation

Run `node scripts/validate.mjs` to check the local package structure. This is a basic package check, not Cursor certification or an end-to-end MCP test.

## Publisher review before release

This package is a draft. Replace `assets/logo.svg` with the official square Outclass logo (and update the manifest path if needed). Review the bundled draft skill against the canonical Outclass skill and confirm the distribution license. `UNLICENSED` is intentionally used until the owner selects a license. Test the plugin in Cursor with an authorized account, including login, project creation, editing, and Figma handoff. Confirm the public repository contains no credentials or private implementation files.

Once verified, submit the public repository at https://cursor.com/marketplace/publish.

## Support

Contact aadarsh@outclass.design for help. Outclass is a third-party service and may require an account or paid usage.
